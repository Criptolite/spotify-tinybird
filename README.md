# A year of listening: Spotify × Tinybird

A small data API and dashboard I built as a product designer, to learn how
[Tinybird](https://www.tinybird.co) works from the user's side.

**Live page:** https://YOUR-GITHUB-USERNAME.github.io/spotify-tinybird/

It shows a year of my Spotify listening (Nov 2025 – Nov 2026): total hours,
top artists, when in the day I listen, and the songs I skip the most. Every
number on the page is fetched live from four SQL endpoints published on
Tinybird.

## How it works

```
Spotify data export (JSON)
  → converted to NDJSON (one play per line)
  → Tinybird data source `listening`
  → 4 SQL endpoints (summary, top_artists, listening_by_hour, most_skipped)
  → docs/index.html fetches the JSON and draws the charts
```

| Endpoint | Returns | Parameters |
|---|---|---|
| `summary` | Plays, hours, artists, songs, skips, first and last play | `start`, `end` |
| `top_artists` | Artists ranked by hours listened | `start`, `end`, `limit` |
| `listening_by_hour` | Plays and hours for each hour of the day (UTC) | `start`, `end` |
| `most_skipped` | Songs with the highest share of plays under 30 seconds | `start`, `end`, `min_plays`, `limit` |

A play under 30 seconds counts as a skip. Times are UTC.

## Project layout

- `datasources/listening.datasource`: the table schema
- `endpoints/*.pipe`: the SQL behind each API endpoint
- `docs/`: the web page (served by GitHub Pages)
  - `config.js` holds a **read-only** token that can only read these four endpoints

The raw listening export is not in this repository; the page only shows
aggregates returned by the API.

## Run it yourself

1. Install the [Tinybird CLI](https://www.tinybird.co/docs/forward) and run `tb login`.
2. Request your own data from Spotify (Account → Privacy settings → Download your data)
   and convert `StreamingHistory_music_*.json` to NDJSON with the fields
   `played_at`, `artist`, `track`, `ms_played`.
3. `tb --cloud deploy`, then `tb --cloud datasource append listening listening.ndjson`.
4. Put your workspace host and a read token in `docs/config.js` and open `docs/index.html`.
