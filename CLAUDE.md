# CLAUDE.md — isle-buildkit (SACDA fork)

`south-asian-canadian-digital-archive/isle-buildkit` is SACDA's fork of
[Islandora-Devops/isle-buildkit](https://github.com/Islandora-Devops/isle-buildkit), the
Docker images behind ISLE. We fork it for one reason: **libvips builds of houdini and
hypercube**, published to GHCR and run by SACDA's site (isle repo) on DEV and PROD,
until upstream ships the same. Everything else comes from upstream's released images.

## Branches

| Branch | What | Builds |
|---|---|---|
| `houdini-vips` | upstream PR #569's branch (libvips instead of ImageMagick; pyramid TIFF) plus our fixes: 8-bit sRGB/grey service sources, tiffsave 16-bit/alpha, co-located sources read in place | `sacda-houdini.yml` → `ghcr.io/south-asian-canadian-digital-archive/houdini:vips-<ISLANDORA_TAG>` |
| `hypercube-vips` | hypercube normalising input with libvips before Tesseract (pyramid TIFF, 16-bit JP2, HEIC) | `sacda-hypercube.yml` → `ghcr.io/…/hypercube:vips-<ISLANDORA_TAG>` and `…-<commit sha>` |
| `hypercube-libvips` | the same hypercube change, cut cleanly for upstream | upstream PR #625 (draft) |
| `issue-609` | houdini reads animated GIFs as frame [0] | upstream PR #610 |
| `main` | mirrors upstream `main` only; no SACDA work | — |

**PROD's images come from `houdini-vips` and `hypercube-vips`.** The isle repo's
`docker-compose.yml` pins houdini to `vips-${ISLANDORA_TAG}` and hypercube to an exact
`vips-${ISLANDORA_TAG}-<sha>` tag (currently a4b5e07 on `hypercube-vips`). This file
lives on both branches; keep them in step.

## Open upstream PRs

- **#569** "add pyramidal tiled tiff support via vips to houdini" — upstream's own branch;
  ours carries extra commits on top. Open.
- **#610** "[houdini] read animated GIFs as frame [0]" (from `issue-609`) — open, awaiting review.
- **#625** "hypercube: convert images with libvips before OCR" (from `hypercube-libvips`) —
  draft; take it out of draft once #569 lands.

When they merge and an upstream release carries them, switch the isle repo back to
upstream images and retire these branches.

## Building

- The SACDA workflows run on push to their branch when `images/houdini/**` or
  `images/hypercube/**` (or the workflow) changes, or by hand (`workflow_dispatch`,
  input `islandora_tag`, default `7.0.22`). Multi-arch (amd64 + arm64), built on
  upstream's released `scyllaridae`/`leptonica` images for that tag.
- The stock `push.yml` ignores the SACDA image branches, and `**/*.md` changes, so docs
  commits build nothing.
- Image tests: `images/<name>/tests/` (fixtures include a pyramid TIFF and a 16-bit JP2).
- Pushing an image rebuild changes what PROD pulls on its next deploy (`make up-workers`).
  houdini's tag floats, so test on DEV first; hypercube's is pinned by sha in the isle repo.

## Upkeep

- On an `ISLANDORA_TAG` bump in the isle repo: merge upstream `main` into the image
  branches, run both workflows with the new tag, update the hypercube sha pin, test on DEV.
- GHCR package visibility/pull access matters: PROD pulls these images.
- Never add AI attribution to commits.
