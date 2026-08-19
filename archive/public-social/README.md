# UCM Related Public Social Archive

[UCM source archive](../README.md) | [Team-account Instagram archive](../instagram_nasaroverucm/README.md) | [Research notes](../../../docs/teams/university-of-central-missouri/public-social-research.md)

This collection preserves HERC material posted by publicly identified UCM team members, official university accounts, or found through the public `@nasaroverucm` tagged surface. It is deliberately separate from the complete **26-post** `@nasaroverucm` profile archive. Nothing in this folder should be counted as another team-account post.

Downloaded August 19, 2026 for research continuity. The public post URL remains the authoritative attribution; the local media are reference copies, not a claim of ownership.

## Archived Posts

| Date | Public source | Local copy | What it adds |
|---|---|---|---|
| 2026-04-13 | [Susan-Carol B. on LinkedIn](https://www.linkedin.com/posts/susan-carol-b-77b424241_nasaherc-artemis-firstplace-activity-7449573956430495744-utxl) | [11-image archive](./linkedin/2026-04-13_susan-carol-b_7449573956430495744/README.md) | Several vehicle photos around a task-tool-focused post; only the vehicle-relevant positions are indexed as design evidence |
| 2026-04-13 | [University of Central Missouri on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7449579952523595776/) | [4-image archive](./linkedin/2026-04-13_university-of-central-missouri_7449579952523595776/README.md) | Official winning specifications plus unusually clear front and rear competition action views, found through Hunter Nelson's public repost |
| 2026-04-19 | [Ian Couch on Instagram](https://www.instagram.com/iancouch77/p/DXVZy0UDoXg/) | [5-image archive](./instagram/2026-04-19_iancouch77_DXVZy0UDoXg/README.md) | Three unusually useful competition views, including a clean unoccupied broadside |
| 2026-04-28 | [Joseph Arnold on LinkedIn](https://www.linkedin.com/posts/joseph-arnold-3191752a2_ucm-sme-engineeringtechnology-activity-7454753882062094336-7HxR) | [20-image archive](./linkedin/2026-04-28_joseph-arnold_7454753882062094336/README.md) | Machining, vehicle-assembly review drawings, occupied controls, pit work, and full-rover views |

The four posts contain **40 images**. Each post folder includes the caption, stable source page, original CDN URLs, dimensions, byte sizes, SHA-256 hashes, and a standard checksum file.

## Gallery Discovery Contract

[`related_social_manifest.json`](./related_social_manifest.json) is the collection entry point. Gallery code can iterate `posts`, open each relative `media_manifest`, and join its records by `position`.

Important fields:

- `collection_kind`: always `related_public_social`, so these records cannot be confused with the team-feed archive.
- `local_directory`: post folder relative to this directory.
- `media_manifest`: per-post list of local filenames and source metadata.
- `archive_scope`: whether the complete public carousel was retained.
- `design_media_positions`: carousel positions useful for studying the rover rather than awards, team context, or mission tools.
- `relationship`: the public evidence connecting the author to the UCM effort.

All media remain discoverable even when `design_media_positions` is a subset. That field is a filter hint, not a deletion list.

## Research Boundary

Only public, HERC-specific material is retained. This archive does not include unrelated personal posts, private accounts, private contact details, or content obtained by bypassing a login or privacy control.
