# Changelog

## 0.4.0 - 17 December 2026

- Added the Print profile methods: createPrintProfileUpload, createPrintProfile, listPrintProfiles and deletePrintProfile (66 operations in all).
- Updated generated types to API spec 2026.11.22: stored_bytes is described, storage destination tests report staged_publication, and transcription language codes are described generically.

## 0.3.0 - 4 November 2026

- Updated generated types and methods for 62 API operations, including caption presets and pipelines.
- Added animated caption, transcription/SRT and advanced caption customisation types.
- Added typed pipeline helpers for estimates, submission, status, outputs, cancellation and retries.
- Preserved idempotency keys across automatic retries.

## 0.2.2 - 2026-11-03

- Added ProRes 4444 MOV with transparency to template output types.
- Added ProRes 422, 422 HQ and 4444 to video media-job conversion types.
- Added a file-conversion example. ProRes exports use 10-bit SDR files; source decoding and effects can limit retained precision. Refresh Browser Node tabs before use.
- ProRes outputs have a 512 MiB cap. ProRes inputs and local-media ProRes jobs remain unsupported.

## 0.2.1 - 2026-11-03

- Typed ProRes 422 and 422 HQ template masters with MOV response and node-capability types.
- Original template frames, PCM audio, a 512 MiB maximum per output and confirmed Browser Node routing.
- ProRes is restricted to template renders; media editing and local-media operations are unchanged.
- Added a 4K ProRes request example. Source canvas precision remains 8-bit SDR.

## 0.2.0 - 2026-11-03

- Typed static image editing and collage requests: crop/resize, rotation/flips, photo adjustments and non-AI auto enhance.
- LUT colour grading with intensity, PNG/text branding, and PNG/JPEG/WebP output controls.
- Video frame extraction/contact sheets, transforms, overlays and background music controls.
- Updated image-output response types and examples. Existing methods remain compatible.

