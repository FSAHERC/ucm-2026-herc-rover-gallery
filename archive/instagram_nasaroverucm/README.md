# UCM NASA Rover Instagram Archive

[Maintained UCM research](../../../docs/teams/university-of-central-missouri/README.md) | [UCM archive index](../README.md) | [Repository home](../../../README.md)

- Source profile: [@nasaroverucm](https://www.instagram.com/nasaroverucm/)
- Captured: August 14, 2026
- Public date range: September 18, 2024 through April 27, 2026

## Open The Archive

- [GitHub gallery](./GALLERY.md) - every post, caption, owner, date, original-post link, and all 161 ordered media positions in a view that renders directly on GitHub.
- [Published inspection gallery](https://fsaherc.github.io/ucm-2026-herc-rover-gallery/) - combines this feed with related posts and references, then adds source and person filters, zoom, manual nametags, and 22 sourced profiles.
- [Public gallery repository](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery) and [complete branch ZIP](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery/archive/refs/heads/main.zip) - all 213 image representations, the MP4, source records, checksums, and the static app.
- [Offline inspection gallery](./gallery.html) - local read-only viewer for the same combined media set.
- [Complete public branch ZIP](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery/archive/refs/heads/main.zip) - all 213 image representations, the frozen 26-post feed, the MP4, related sources, reference images, gallery, profiles, manifests, and checksums.
- [Complete JSON manifest](./archive_manifest.json) - post order, captions, owners, dates, source URLs, dimensions, byte sizes, SHA-256 hashes, and video metadata.
- [Normalized profile index](./profile_posts.json) - the 26 recovered profile posts before media download.
- [Post CSV](./post_index.csv) and [161-item media CSV](./media_index.csv) - spreadsheet-friendly source and file indexes.
- [Post folders](./posts/) - full-resolution files plus per-post source records.

## Capture Summary

- **26 public posts** and **161 ordered post items**.
- **160 photographs** plus **one video**.
- Every photograph was downloaded from the first, uncropped, highest-resolution image candidate exposed in Instagram's hydrated post data. Nothing was upscaled.
- The sole video item is slide 5 of the April 8, 2026 post `DW3nstiDl98`. Its highest exposed **720 x 540 cover frame** is included as image `05.jpg`; the actual **960 x 720, 18.782-second H.264/AAC MP4** is also preserved as `05_video.mp4`.
- Owner split: `nasaroverucm` 23 posts / 148 items; `ucm.iss` 1 / 9; `ranar_equipment` 1 / 3; `ucm_sist` 1 / 1.
- Format split: 21 carousels / 156 items and five single-image posts.
- The downloaded JPEG set is about 37 MB; the verified release bundle with the video, manifests, indexes, and gallery is about 39 MB.

Integrity checks passed for all 161 JPEG representations: expected count, JPEG MIME type, on-disk dimensions, manifest dimensions, and SHA-256 hashes. There are no duplicate hashes and no missing carousel positions.

The logged-out profile grid initially exposed only the newest subset, while profile metadata reported 26 posts. Public profile pagination recovered all 26 records; each post's embedded structured media object then supplied the complete ordered carousel and image candidates. No signed-in session or private content was used.

## What Each Post Folder Contains

- `NN.jpg`: the ordered, highest-resolution image for that carousel position.
- `NN_video.mp4`: the highest-resolution exposed video, when the position is a video.
- `post.json`: profile metadata joined to downloaded-file dimensions, hashes, and source-item metadata.
- `source_manifest.json`: the exact ordered media objects extracted from the post page, including candidate selection and video metadata.
- `media_manifest.json` and `video_manifest.json`: compact downloaded-file inventories.
- `page.html`, `network.txt`, and `browser.log`: retained only in the local capture workspace and intentionally excluded from GitHub because browser captures can contain transient request and device metadata. The committed `source_manifest.json` preserves the normalized evidence used for extraction.
- `source_urls.txt`: selected Instagram CDN image URLs. CDN links can expire; the local copies and Instagram post URL are the durable research record.

## Highest-Value 2026 Rover Posts

| Event / post | Local folder | What it contains |
|---|---|---|
| Design Review, posted Dec. 15, 2025 | [14 / `DSTcGcnDiSO`](./posts/14_2025-12-15_DSTcGcnDiSO/) | Nine presentation photographs. Legible design-slide titles include Vehicle Design Summary, Frame, Seats, Lever Assist, Mitigations and Controls, and PHA (Personnel Hazard Analysis). Frame, seat, and lever slides visibly contain engineering drawings/CAD plus decision matrices; no small dimensions or scores survive the source resolution. |
| Early frame fabrication, Jan. 25 | [13 / `DT83400ktCc`](./posts/13_2026-01-25_DT83400ktCc/) | Cutting, milling, sanding/deburring, perforated frame stock, and a large curved rim-like workpiece. |
| Manufacturing, Feb. 13 | [12 / `DUuZhsPjr4M`](./posts/12_2026-02-13_DUuZhsPjr4M/) | CNC turning, manual milling, water-jet-cut rings, tube/pipe bending, welding, machined pins and bearings, and a close view of the ribbed flexible tread band. |
| Subassembly fabrication, Feb. 22 | [10 / `DVFDVpCDsiB`](./posts/10_2026-02-22_DVFDVpCDsiB/) | Five-spoke wheel assembly, perforated double rim rings, curved seat frames, seat welding, a gearbox/mount close-up, and early chassis assembly. |
| ORR presentation, event Mar. 5 / posted Mar. 13 | [09 / `DV2qeYqjsSJ`](./posts/09_2026-03-13_DV2qeYqjsSJ/) | Four photos of the Operational Readiness Review. Vehicle Assembly shows fabrication photos and multi-view/four-wheel chassis CAD; Team Contingency Planning shows equipment close-ups and bullets. Small labels and dimensions are unrecoverable. |
| Final fabrication, Mar. 22 | [08 / `DWNQtdDDmKc`](./posts/08_2026-03-22_DWNQtdDDmKc/) | Best build documentation: central sleeve/articulating joint, frame and axle assembly, machined hub parts, wheel/tread assembly, nearly complete rover, and a clearly branded **Pinion** crank gearbox with a casing marked **C1.9** mounted at a rover pedal station. The lock arrangement remains unknown. |
| Scholars Symposium, event Apr. 2 / posted Apr. 5 | [05 / `DWwk9tbjtVI`](./posts/05_2026-04-05_DWwk9tbjtVI/) | Ten photos of the completed rover and drivetrain-comparison poster; a Pinion wordmark remains visible on the mounted drivetrain, and matching upright station architecture appears at both seats. |
| Departure, Apr. 8 | [04 / `DW3nstiDl98`](./posts/04_2026-04-08_DW3nstiDl98/) | Five stills plus the account's only video, documenting team departure and sponsors rather than detailed rover hardware. |
| Winner post, Apr. 13 | [03 / `DXFe3RjFKHp`](./posts/03_2026-04-13_DXFe3RjFKHp/) | Eight competition and award images, including front, side, obstacle, finish-line, and pit views of rover No. 148. [Item 7](./posts/03_2026-04-13_DXFe3RjFKHp/07.jpg) clearly shows two Pinion-branded gearbox/crank units and their output chains on the competition-site rover. |
| Sponsor winner post, Apr. 16 | [02 / `DXNA3N2kemF`](./posts/02_2026-04-16_DXNA3N2kemF/) | Three high-resolution team/rover competition photographs. |
| UCM ISS winner post, Apr. 27 | [01 / `DXotbQ4oDX6`](./posts/01_2026-04-27_DXotbQ4oDX6/) | Nine high-resolution team, competition, fabrication, and testimonial graphics. |

The other 16 folders preserve outreach, event, 2025 competition, and account-history material. Those images are useful context but must not be mistaken for the 2026 rover. In particular, [folder 11 / Feb. 15, 2026](./posts/11_2026-02-15_DUzkXvNjtMn/) explicitly shows the **previous year's rover** at an outreach event; its hardware is not evidence about the 2026 competition design.

## Design evidence in this archive

The March 22 [item 6](./posts/08_2026-03-22_DWNQtdDDmKc/06.jpg) shows a Pinion gearbox marked `C1.9` on the late-stage rover. The April 13 [item 7](./posts/03_2026-04-13_DXFe3RjFKHp/07.jpg) shows two Pinion-branded crank units and their output chains on competition-site rover 148. See the [maintained drivetrain analysis](../../../docs/teams/university-of-central-missouri/drivetrain-research.md) for the tested/installed/event distinction and the remaining model and run-continuity limits.

## Reproduction

- [`scrape_ucm_instagram.sh`](../../../scripts/scrape_ucm_instagram.sh) rebuilds the media archive from the frozen `profile_posts.json` post list and validates the downloaded files.
- [`extract_instagram_post.rb`](../../../scripts/extract_instagram_post.rb) parses Instagram's embedded structured data, preserves carousel order, and selects the maximum-resolution uncropped candidate.
- [`build_instagram_gallery.rb`](../../../scripts/build_instagram_gallery.rb) regenerates `GALLERY.md`, the combined `gallery.html`, and both CSV indexes. The GitHub gallery and CSVs come from `archive_manifest.json`; the HTML viewer also discovers the related-social and curated-reference manifests.

External images remain the property of their respective creators. This directory is a research-preservation copy with source attribution, not a claim of ownership.
