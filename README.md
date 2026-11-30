# Metro Watch Tower (the tabloid edition)

Collects Metro's public RSS feed hourly into a rolling archive and prints it as a tabloid front page.

- Page: `docs/index.html`
- Feed list: `feeds.txt` (one URL per line)
- Categories: rules inside `docs/index.html` map feed tags and headlines onto the master category list
- Keep your history: before the first run, upload your existing `stories.json` from the old repository into `docs/data/`. The script merges new stories into it.
- Run locally: `python fetch_feed.py`, then `python -m http.server --directory docs`
