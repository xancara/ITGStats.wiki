# ITG Stats wiki (source)

These Markdown files are the setup wiki for the ITG Stats Twitch extension and Simply Love
module. They're written in **GitHub Wiki** conventions so they can be dropped straight into a
wiki repo (`<repo>.wiki`), but they also render fine when browsed here in `wiki/`.

## Pages

| File | Page |
|---|---|
| `Home.md` | Landing page / quick start (GitHub wiki uses `Home` as the front page) |
| `_Sidebar.md` | Navigation sidebar (GitHub wiki renders this on every page) |
| `Overview.md` | What it is, what viewers see, privacy, requirements |
| `Twitch-Extension-Setup.md` | Step 1 - install/activate + generate key (with click paths) |
| `Module-Installation.md` | Step 2 hub - full vs. portable, download the module |
| `Module-Installation-Windows.md` | Step 2 (Windows) |
| `Module-Installation-macOS.md` | Step 2 (macOS) |
| `Module-Installation-Linux.md` | Step 2 (Linux) |
| `Configuration-Reference.md` | Every `itgstats.ini` / `Preferences.ini` option |
| `Verify-and-Go-Live.md` | Step 3 - confirm the connection, go live |
| `Troubleshooting.md` | Symptom -> fix |
| `images/` | Screenshots (see `images/README.md` for the shot list) |

## Conventions

- **Internal links** use the GitHub-wiki form `[text](Page-Name)` - the page name is the
  filename without `.md`. These resolve automatically in a GitHub wiki. (When browsing the raw
  files here, add `.md` mentally.)
- **Images** are referenced as `images/<name>.png`; the placeholders to fill in are listed in
  `images/README.md`.
- Screenshots are **not yet captured** - the pages reference the intended filenames so real
  captures can be added later without touching the prose.

## Publishing to a GitHub wiki

The wiki lives in a separate git repo alongside the code repo. To publish:

```bash
git clone https://github.com/xancara/ITGStats.wiki.git
cp -r wiki/*.md wiki/images ITGStats.wiki/     # keep _Sidebar.md; it becomes the nav
cd ITGStats.wiki
git add -A && git commit -m "Add setup wiki" && git push
```

(Enable the wiki in the GitHub repo's Settings first if it isn't already.)
