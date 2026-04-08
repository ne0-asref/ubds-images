# ubds-images

Image cache for boards in [ne0-asref/ubds-database](https://github.com/ne0-asref/ubds-database). PR-driven — humans or automated pipelines submit content via pull requests, validated by `.github/workflows/validate-images.yml`.

## Directory layout

```
images/
  {board-slug}/
    cover.png             # primary board image, one per board
    cover.manifest.json   # provenance + is_top_view flag
    pinout.png            # pinout image, optional
    pinout.manifest.json  # provenance for pinout
```

Slug directories are created on demand by the first content PR for that slug. Boards with no image content yet have no directory — the stable URL below will 404, and downstream renderers handle the empty state.

## Filename rules (CI-enforced)

- **Only** these four filenames are allowed inside any `images/{slug}/`:
  `cover.png`, `cover.manifest.json`, `pinout.png`, `pinout.manifest.json`.
- **PNG only.** No JPEG. Contributors must convert before committing. CI runs `file` against each image and rejects non-PNG content.
- **Max size** 1 MB per image.
- Every `{slug}/` directory must correspond to a real slug in `ne0-asref/ubds-database`. CI enforces this cross-repo.

## Stable URL contract

Every board's image URL is a predictable function of its slug:

- **Cover:** `https://raw.githubusercontent.com/ne0-asref/ubds-images/main/images/{slug}/cover.png`
- **Pinout:** `https://raw.githubusercontent.com/ne0-asref/ubds-images/main/images/{slug}/pinout.png`

These URLs are populated once in `ubds-database` board YAMLs (`meta.image_url` and `meta.pinout_image_url`) and never change. If content hasn't landed yet, the URL 404s — that is the expected empty state.

## Manifest schema

Every image file has a sibling `*.manifest.json` file containing machine-readable provenance. Schema: [`schema/image-manifest.v1.schema.json`](schema/image-manifest.v1.schema.json). Validated in CI against each committed manifest.

Required fields: `source_url`, `fetched_at`, `content_hash`, `vendor`, `type` (enum: `cover` | `pinout`).
Optional fields: `is_top_view` (boolean, only valid when `type == "cover"`), `etag`, `license_note`.

The `is_top_view` flag on cover images identifies raster photos that downstream pipelines can vectorize into SVG for the simulation UI.

## Licensing

This repo uses a **mixed-license** model. See [`LICENSE`](LICENSE) for the three regimes and their attribution requirements. **There is no single repo-wide license** — per-image provenance in each manifest's `source_url`, `vendor`, and `license_note` fields is authoritative.

## Contributing

To add an image for a board:
1. Verify the board slug exists in `ne0-asref/ubds-database`.
2. Create `images/{slug}/cover.png` (and/or `pinout.png`) with a PNG file ≤ 1 MB.
3. Create the matching `cover.manifest.json` (and `pinout.manifest.json`) per the schema. Record source URL, fetch date, SHA-256 content hash, vendor, and — for cover images — whether it's a top-view shot.
4. Open a PR. CI will validate. If green, a maintainer merges.

No image content ships in the initial import (2026-04-08). All boards start empty. Contributions welcome.
