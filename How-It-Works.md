# How It Works

## MySQL dump → SQLite

`import_mysql_dump()` (`generator/db.py`) converts a `mysqldump` output file into a SQLite database — no MySQL client needed at any point. It strips MySQL-only syntax (backtick identifiers, `AUTO_INCREMENT`, `ENGINE=`, charset/collation declarations, MySQL integer/text type names) and rewrites it to SQLite equivalents.

Every one of those substitutions runs only *outside* single-quoted string literals (`_split_by_string_literals()`/`_apply_outside_strings()`) — a real forum post can contain text that merely *looks* like SQL syntax (someone quoting a `CREATE TABLE` statement, or showing a code example with backticks), and a plain regex over the whole file would silently mangle that stored content the same as real syntax. This was a real, confirmed bug on a real dump before the fix.

The resulting SQLite database is built in a system-temp file, never under `--output` — it holds the entire dump verbatim (private messages, password hashes, email addresses, everything), so it must never end up in a directory that might get published as-is. It's deleted once the run that needed it finishes.

`PhpbbDatabase` (also in `db.py`) is the query layer on top of that SQLite database — one method per real phpBB table/concern (`get_forums()`, `get_topics()`, `get_posts()`, `get_attachments()`, `get_profile_fields()`, etc.), each applying phpBB's own real visibility/exclusion rules (`topic_visibility`/`post_visibility = 1`, `in_message = 0` for attachments, password-protected forums excluded by default) rather than returning raw table contents.

## BBCode parsing

`PhpbbBBCodeParser.convert()` (`generator/bbcode.py`) is the single entry point, and it dispatches to one of two independent code paths depending on how phpBB actually stored the text:

- **Legacy UID-annotated BBCode** — `[b:abc123]text[/b:abc123]`, phpBB's older storage format. Handled by `_convert_bbcode()` and a chain of regex substitutions.
- **XML markup** — `<r><B><s>[b]</s>text<e>[/b]</e></B></r>`, phpBB 3.2+'s newer format. Handled by `_convert_xml_markup()`. The `<s>`/`<e>` tags hold the *original* BBCode bracket syntax as a visual hint for phpBB's own WYSIWYG editor and are normally stripped entirely — except when they wrap a bare `[img]`/`[/img]` tag with no other markup around it, which is preserved specifically so the image-resolution logic further down still has bracket text to match against.

Both paths funnel through the same helpers for the things that matter regardless of format:

- **`_is_safe_url()`** — allowlists `http(s)`/`ftp(s)`/`mailto` plus scheme-less (relative/anchor) links for every rendered `href`. phpBB never validated a stored `[url=...]`'s scheme at write time, so a real dump can carry old spam/exploit content using something like `javascript:` — this stops it from becoming a live, clickable, executing link.
- **`_stash_code_blocks()`/`_restore_code_blocks()`** — `[code]...[/code]` content is extracted *before* any other substitution can reach into it, and restored last with the real content HTML-escaped. Without this, formatting/link/quote substitutions would also fire inside a code example's own text (e.g. a literal `[b]` shown as an example rendering as real bold instead of the text it is), and unescaped content could let a literal `<script>` in a code example execute.
- **`_rewrite_internal_link()`/`_is_same_board_host()`** — a post's own link back to `viewtopic.php?t=N` gets rewritten to a relative `topics/N.html` link *only* when the link's host is actually recognized as this board (via `--board-hosts` plus the dump's own `server_name`). A topic id alone isn't enough: it's just a small integer, and an unrelated phpBB install (confirmed on a real dump: thousands of links to other real boards) can easily reuse the same one for a completely different topic.

## Pagination and page-aware linking

Long topics are split into pages of `TOPIC_PAGE_SIZE` posts each (currently 25) — `compute_post_pages()` builds a `{post_id: page_number}` map across every topic before any page is rendered, and `paginate_posts()` splits a topic's ordered post list into per-page chunks. Page 1 keeps the topic's existing `topics/<id>.html` URL; page 2 onward is `topics/<id>-p<N>.html`.

Because a same-archive link to a *specific post* (`#pNNNN`) needs to know which page that post landed on — not just which topic — the `{post_id: page}` map is threaded into `PhpbbBBCodeParser` itself, so `_rewrite_internal_link()` can point at `topics/<id>-p<N>.html#p<post>` instead of always page 1.

A forum's own topic-listing page gets the same treatment for a different reason: some forums have far too many topics to fit on one page (a real one on phpbbmodders.net has 2,377). `paginate_topics()` splits a forum's topics into pages of `FORUM_PAGE_SIZE` each, same `<id>.html` / `<id>-pN.html` naming as topics. What actually goes into a page is more subtle than just slicing the list, though — confirmed against phpBB 3.3.x's own `viewforum.php` rather than guessed: announcements (forum-level and global) are queried separately and shown on *every* page, not counted against a page's capacity, while sticky topics share the same paginated query as normal topics and appear on just the one page they naturally sort into. `render_forums()` mirrors this split exactly (an `announcements` list rendered on every page, a separately-paginated sticky+normal list). The page-number control itself also mirrors real phpBB: `paginate_page_numbers()` ports phpBB's own truncation algorithm from `phpbb/pagination.php`, so a heavily-paginated forum shows `1 2 3 4 5 … 48` instead of listing every page and wrapping across several lines.

`--redirect-format`'s old-URL redirects get the same treatment as both kinds of pagination. For a topic, a real `?t=X&p=Y` bookmark to a post beyond page 1 needs its own small rule block per page, matching an *exact alternation* of that page's real post ids, not a numeric range — Apache's own `RewriteCond` comparison operators are lexicographic, not numeric, so a range check would misorder ids of different digit lengths on a large enough dump. For a forum, a `?f=X&start=Y` bookmark works the same way but is simpler: a page's `start` offset is an exact, deterministic multiple of `FORUM_PAGE_SIZE`, so a plain literal match per page is enough, no alternation needed.

nginx needed real, live-tested care here that isn't obvious from its docs alone: its `if` directive only accepts a *bare variable* as its left-hand operand, not an inline compound expression — writing `if ($arg_t:$arg_p ~ "...")` directly *looks* like it combines the two query arguments into one order-independent string to match against, but it silently never matches anything, since nginx doesn't evaluate that expression the way it appears to. This shipped as a real, undetected bug for a while (only Apache's own redirects had been tested against a real server). The fix is to assign the combined value to a variable with `set` first (`set $topic_page_key "$arg_t:$arg_p";`), then test *that* variable in the `if`. The same applies to the forum case (`$forum_page_key`) and to the generic (non-paginated) topic/post fallback, which had its own related bug: it checked `$arg_p`'s presence but built its destination from `$arg_t` without checking `$arg_t` at all, so a `p`-without-`t` request could build a broken `/topics/.html#p123`.

## Template rendering

Jinja2 templates (`generator/templates/`) render each page type: `index.html` (board index), `forum.html` (one per forum, topic listing), `topic.html` (one per topic page), `user.html` (profile pages). `render_forums()`/`render_topics()`/`render_users()`/`render_index()` in `generate.py` drive this — each builds the exact context dict a template needs (resolved authors, ranks, avatars, attachments, edit history, poll data, pagination info) and writes the result to `output/`.

Two separate `PhpbbBBCodeParser` instances exist per run, one for site-root-depth pages (`index.html`, needing `assets/...` paths) and one for one-level-deep pages (`forums/`/`topics/`/`users/`, needing `../assets/...`) — content like a forum description or the board-wide announcement is shown on both depths and needs its embedded asset/internal links resolved differently at each.
