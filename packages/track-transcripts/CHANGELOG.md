# Changes

## Version 5.0.0 - November 7, 2026

- Require `@gnomad/region-viewer` 7.0.0 and `@gnomad/track-regions` 4.0.0. Apps must use region-viewer 7.0.0 so tracks share one cursor.
- Forward `positionInspection` from `TranscriptsTrack` to every transcript row's region-viewer `Track`, so expanded transcripts can show the synchronized cursor line.
- Add `renderTranscriptReadout({ position, transcript })` for a per-row readout; it opts rows in without `positionInspection`. Rows are 10px tall, so keep it compact (8px text, `lineHeight: 1`).
- Default `showPositionBadge` to `false` on transcript rows, since the badge is taller than a row. Set it in `positionInspection` to turn it back on.

## Version 2.0.1 - December 1, 2021

- Update required version of `@gnomad/region-viewer`

## Version 2.0.0 - August 11, 2021

Simplify the transcripts track component.

- Remove "active transcript" and expanded/collapsed state [(244f9e0)](https://github.com/broadinstitute/gnomad-browser-toolkit/commit/244f9e06beadda6ad87e48e0c97bdb69edfd6d91)
- Remove version of track that rendered GTEx tissue expression [(678f068)](https://github.com/broadinstitute/gnomad-browser-toolkit/commit/678f06879d641194aeae5261849b6bab201b4ba2)
- Remove button to download plot (replaced with an imperative handle) [(f66d7e0)](https://github.com/broadinstitute/gnomad-browser-toolkit/commit/f66d7e0ce8b827743b51fb91c8a311cbf44edf58)
- Export TranscriptPlot component [(60380ef)](https://github.com/broadinstitute/gnomad-browser-toolkit/commit/60380ef6fbb20a6fda0589c6049e59cb71445883)

## Version 1.0.1 - July 20, 2021

- Update required version of `@gnomad/region-viewer`

## Version 1.0.0 - July 1, 2020

Initial release
