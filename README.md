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
- Manual image nametags with normalized image-relative anchors, accessible tag lists, cross-device sync, and no face recognition
- Searchable per-image descriptions with device-local drafts, plus publishing through the configured API using a separate editor code that is never embedded in Pages
- Shared custom people with a display name, bio or summary, and optional public profile URL
- Device-local personal notes that are never uploaded, even when a custom public profile is shared
- A saved drawing layer per image, with local drafts, undo, clear, and explicit publication for everyone
- Versioned annotation JSON export containing local drafts and a read-only shared-annotation snapshot; import never republishes the shared snapshot
- A remembered client-side PIN curtain with an explicit **Lock site** control

The 213 count describes archived image representations, not 213 claims of unique authorship or copyright. One video position has both its cover image and the exposed MP4. Two resolutions of the public symposium poster are retained because they came from separate source renditions.

## Browse or download

- [Published gallery](https://fsaherc.github.io/ucm-2026-herc-rover-gallery/)
- [Public repository](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery)
- [Download the complete `main` branch as a ZIP](https://github.com/FSAHERC/ucm-2026-herc-rover-gallery/archive/refs/heads/main.zip)
- [Site inventory](./site_manifest.json)
- [SHA-256 checksums](./SHA256SUMS)

The gallery works without a build step. Open `index.html` locally or serve this directory with any static web server; both entry points ask for the PIN.

## PIN privacy boundary

The PIN is a casual viewer curtain, not an authentication service or encryption. It blocks normal interaction with `index.html` and remembers a successful entry in that browser for 30 days. The unsalted SHA-256 hash is public, so a short PIN can be guessed offline. The repository, direct media URLs, unencrypted localStorage annotations, and unencrypted JSON exports also remain outside a real security boundary. Do not use the gate or personal-notes field to protect sensitive information.

## Sources and reuse

Each gallery item links back to its original Instagram, LinkedIn, UCM Magazine, or Scholars Symposium source. The local copies are preserved for research, criticism, documentation, and source verification; they are not a transfer of ownership or a blanket reuse license. Read [NOTICE.md](./NOTICE.md) before reusing material.

## Rebuild

This site is assembled from the maintained research archive by `scripts/build_ucm_pages_site.rb` in the source research repository. An initial build accepts a plaintext PIN at build time through `--pin` or `UCM_GALLERY_PIN`; repeat builds accept the existing SHA-256 through `--pin-hash` or `UCM_GALLERY_PIN_HASH`. The optional shared-annotation Worker URL is supplied with `--api-url` or `UCM_GALLERY_API_URL`; only that public URL is embedded. The builder hashes the PIN immediately and never writes it, although a literal `--pin` value may remain visible in shell history or a process listing. The build deliberately excludes saved HTML pages, browser logs, network traces, cookies, and session data.
