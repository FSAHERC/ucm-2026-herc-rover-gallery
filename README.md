# UCM 2026 HERC Rover Design Gallery

**[Open the published gallery](https://fsaherc.github.io/ucm-2026-herc-rover-gallery/)**

This repository hosts a source-linked visual archive of the University of Central Missouri's 2026 Human Exploration Rover Challenge vehicle. The gallery opens on **Vehicle design evidence**; the **All** filter exposes every preserved carousel item.

## What is here

- 161 image representations and one video from 26 posts on the public `@nasaroverucm` Instagram feed
- 40 images from four public, HERC-specific Instagram and LinkedIn carousels by UCM, team members, and an adviser
- 12 UCM Magazine and Scholars Symposium reference-image representations
- Original post links, captions, carousel order, dimensions, SHA-256 hashes, and normalized source metadata
- A dependency-free browser with search, source and person filters, full-screen viewing, zoom, pan, downloads, and keyboard navigation
- A sourced 22-person UCM roster with public roles, bios, evidence notes, confidence labels, and profile links in [`data/people.json`](./data/people.json)
- Manual image nametags with image-relative positioning, accessible tag lists, and no face recognition
- Private-local personal notes and custom people, autosaved in browser localStorage and never uploaded by this static site
- Versioned annotation JSON export plus confirmed merge or replacement import

The 213 count describes archived image representations, not 213 claims of unique authorship or copyright. One video position has both its cover image and the exposed MP4. Two resolutions of the public symposium poster are retained because they came from separate source renditions.

## Browse or download

- [Published gallery](https://fsaherc.github.io/ucm-2026-herc-rover-gallery/)
- [Public repository](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery)
- [Download the complete `main` branch as a ZIP](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery/archive/refs/heads/main.zip)
- [Site inventory](./site_manifest.json)
- [SHA-256 checksums](./SHA256SUMS)

The gallery works without a build step. Open `index.html` locally or serve this directory with any static web server.

## Sources and reuse

Each gallery item links back to its original Instagram, LinkedIn, UCM Magazine, or Scholars Symposium source. The local copies are preserved for research, criticism, documentation, and source verification; they are not a transfer of ownership or a blanket reuse license. Read [NOTICE.md](./NOTICE.md) before reusing material.

## Rebuild

This site is assembled from the maintained research archive by `scripts/build_ucm_pages_site.rb` in the source research repository. The build deliberately excludes saved HTML pages, browser logs, network traces, cookies, and session data.
