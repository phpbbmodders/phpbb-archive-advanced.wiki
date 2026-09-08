# CLI Reference

```bash
.venv/bin/python -m generator.generate --dump dump/ --output output/ [flags...]
```

`--dump` and `--output` are the only two required for a minimal run. Every other flag is optional and adds one specific piece of behavior. This page groups every flag by purpose; the [Diagnostic Modes](Diagnostic-Modes) page covers `-l`/`-m`/`-i`/`-c` separately, since those replace a real build rather than adding to it.

## Required

| Flag | Purpose |
|---|---|
| `--dump DUMP` | Path to the `dump/` directory (the `.sql` file, `config.php`, `files/`, `images/`, `styles/`) |
| `--output OUTPUT` | Path to write the generated archive to |

## Privacy and exclusion

- **`--exclude FILE`** — JSON file of forum/category IDs to leave out of the archive entirely: `{"categories": [...], "forums": [...]}`. Excluding a category also excludes everything under it, recursively (see `expand_exclusions_recursively()`) — list just the top-level id(s) you want hidden. Attachments and external images used only in excluded forums are never copied or downloaded. Use `-l`/`--list-forums` to find `forum_id` values.
- **`--password-override FILE`** — every forum with a phpBB access password set (`phpbb_forums.forum_password`) is excluded automatically, the same as `--exclude` — a static archive has no login to gate access behind. This JSON file (`{"forums": [...]}`) opts specific forums back in, for an archive owner who knows the real password and consents to archiving that content.

## Avatars, attachments, and external images

- **`--avatar-overrides FILE`** — JSON file mapping `user_id` to a local avatar image, for avatars the generator can't fetch or decode on its own. Build a starter template with `-m`/`--missing-avatars` (see [Diagnostic Modes](Diagnostic-Modes)).
- **`--url-mirrors FILE`** — JSON file of `{"url_prefix": "local_dir"}` mappings. Any external `[img]`/avatar URL starting with a prefix is looked up in the matching local directory first, instead of being fetched over the network — useful when a source site blocks the generator (e.g. Cloudflare) but you have direct filesystem access to its files.
- **`--ignore-hosts FILE`** — JSON array of hostnames (e.g. `["tinypic.com"]`) to skip entirely without a network attempt — matches subdomains too. For hosts you already know are permanently gone, so `--incremental` doesn't keep paying their timeout on every future run.
- **`--attachment-recovery DIR`** — directory with the same layout as an attachment source (`physical_filename`-named files) to check for a working copy of any attachment that's missing or fails to decode from the main dump — e.g. a separately-collected backup unaffected by the same corruption. A working copy found there replaces the broken one instead of it being dropped.

## Regeneration behavior

- **`--incremental`** — keep previously-downloaded attachments/avatars/external images instead of re-fetching everything — only failed URLs are retried. Generated pages are still rebuilt fresh every run. Off by default.
- **`--regen-light`** — skip the network entirely for remote avatars/external images not already cached in an existing `output/` (instead of attempting and retrying failures like `--incremental` does) — implies `--incremental`. For quickly re-rendering HTML/template changes against an `output/` you've already run a full generate on; the exact set of resolved images doesn't change for that run. Off by default.

## Appearance

- **`--style-css FILE`** — replace the archive's built-in neutral stylesheet with a custom one (e.g. colors approximating a specific board's own theme). Every page links `assets/style.css` rather than inlining it, so this file (or a hand-edited `assets/style.css` copy) can also just be dropped into an already-generated archive to re-theme it without regenerating anything.
- **`--theme {light,dark}`** — which built-in neutral palette to use. Has no effect when `--style-css` is given, since a custom stylesheet is its own fixed palette.
- **`--profile-position {left,right}`** — which side of a post the poster's profile sidebar (avatar, rank, post count) sits on in viewtopic. Defaults to `left`, matching phpBB's own layout.
- **`--pagination-align {left,center,right}`** — horizontal alignment of the topic/forum pagination controls (Previous/page-number-list/Next). Defaults to `left`.
- **`--search-position {left,right}`** — which side of the header's "Static archive" line the Search link sits on, when `--search` is given. Defaults to `right`.
- **`--favicon FILE`** / **`--favicon-url URL`** — a local image file, or fetch one live from a URL (for a board's real favicon, which doesn't live anywhere in a bare SQL dump). A URL that can't be reached is skipped with a warning rather than failing the whole run.
- **`--logo FILE`** / **`--logo-url URL`** — shown in the header in place of the plain site-name text, scaled to fit (max-height 50px by default). Same local-file-or-live-URL choice as the favicon.
- **`--logo-natural-size`** — show the logo at its own original size instead of scaling it to fit the header.

## Content

- **`--announcement FILE`** — plain text file of BBCode (e.g. `"[b]This board is now a read-only archive.[/b]"`) shown as a notice on the index, every forum page, and every topic page. Not pulled from the dump — written fresh for the archive itself.
- **`--board-hosts FILE`** — JSON array of extra hostnames this board is also known to have been reachable at (e.g. a former domain), in addition to the dump's own `phpbb_config.server_name`. Used to recognize a post's own `viewtopic.php` link back to the board so it gets rewritten to a relative in-archive link — without this, only a link using the domain currently in the dump is recognized. A topic id alone isn't enough to tell two boards apart: it's just a small integer, and two unrelated phpBB installs (or the same board on an old and current domain) can easily reuse the same one for a completely different topic.

## Discoverability

- **`--sitemap-url URL`** — absolute base URL the archive will be hosted at (e.g. `https://archive.example.com/`) — writes `output/sitemap.xml` (index, every forum, every topic, plus every page of a paginated topic — see [How It Works](How-It-Works)) and `output/robots.txt` pointing at it. Every other link the archive generates is relative so it works at any path; sitemap entries can't be, which is why this needs an explicit absolute URL rather than being inferred.
- **`--search`** — adds a dedicated `search.html` (linked from every page's header) indexing every generated page with [Pagefind](https://pagefind.app/), a static client-side search engine. Requires the `pagefind[bin]` package and runs it as a subprocess after every other page is written.
- **`--redirect-format {apache,nginx}`** — writes a server-config snippet (`output/.htaccess` for apache, `output/nginx-redirects.conf` for nginx) that 301-redirects the live board's old dynamic URLs (`viewtopic.php`/`viewforum.php`/`memberlist.php`) to this archive's own static pages. Deep links to a specific post in a paginated topic, and to a specific page of a paginated forum's topic listing (a `start=` offset), are both handled correctly — see [How It Works](How-It-Works) for how.
- **`--redirect-old-prefix PATH`** — path the live board's scripts were actually installed under (e.g. `"board"` if it was reachable at `.../board/viewtopic.php`). Auto-detected from the dump's own `phpbb_config.script_path` by default; only pass this to override that (e.g. the board moved to a different path after the dump was taken). Use `""` to force no prefix. Has no effect without `--redirect-format`.
