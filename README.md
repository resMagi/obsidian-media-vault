# 📼 chronicle — example media vault

An example of a filled vault built on [obsidian-media-starter-vault](https://github.com/resMagi/obsidian-media-starter-vault) (v1.1.0) — films, series and books, watched and still to watch. Check out the starter if you want your own.

What it shows on top of the starter:

- a filled dashboard, history and watch lists
- a small customization: a `gf` property in the movie/series templates and two extra lists (`Movies gf watch list`, `Series gf watch`) for things to watch together — the regular watch lists hide those

---

## Setup

1. Clone this repo
2. Open the `chronicle/` folder as a vault in Obsidian (1.13 or newer)
3. Turn on community plugins and enable the CSS snippets `full-width` and `media-dashboard`
4. Add a TMDB access token in **Settings → Media DB** (see the [starter README](https://github.com/resMagi/obsidian-media-starter-vault#5-add-your-tmdb-access-token))

The notes here were imported from OMDb before the starter switched to TMDB; their links point to IMDb and Letterboxd.

## Updating

```bash
curl -fsSL https://raw.githubusercontent.com/resMagi/obsidian-media-starter-vault/main/update.sh | bash -s -- chronicle
```
