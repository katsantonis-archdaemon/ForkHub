# ForkHub Catalog

Community-run catalog for the ForkHub app (a patched build of PortHub,
whose original server/account system was shut down).

## How this works

The app fetches `games.json` from this repo's `main` branch directly
(`raw.githubusercontent.com`) instead of talking to a backend. Every
game entry's `github_repo` field also lets the app's built-in
"Releases" browser pull downloadable files straight from that repo's
GitHub Releases, with no server involved.

## Adding a game

1. Copy a block from `games.json` and fill in the fields. Required
   fields: `id` (must be unique), `name`, `download_url` and/or
   `github_repo`.
2. If you're hosting the port's files as GitHub Releases on another
   repo, put that repo's URL in `github_repo` and you can leave
   `download_url` blank — the app will let users browse releases
   directly.
3. Commit to `main`. The app re-checks this file periodically (and
   on every fresh launch), no app update needed.

## Field reference

See the table below for every field the app reads.

| Field | Type | Notes |
|---|---|---|
| id | string | Must be unique across the catalog |
| name | string | |
| description | string | |
| category | string | |
| version | string | |
| release_date | string | |
| size | string | Free text, e.g. "1.2 GB" |
| android_version | string | |
| architecture | string | |
| ram_minimum / ram_recommended | string | |
| cpu_minimum / gpu_minimum | string | |
| cover_url | string | Direct image URL |
| screenshots | array of strings | Direct image URLs |
| download_url | string | Direct file URL (optional if github_repo is set) |
| video_url | string | Optional |
| featured | boolean | Shows in featured section |
| github_repo | string | Enables in-app GitHub Releases browser |
| uploader_name / uploader_email | string | Optional attribution |
| added_at | number | Unix timestamp, milliseconds |
