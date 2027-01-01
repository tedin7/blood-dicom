# Changelog

All notable changes to `lastra` (`dicom`) are documented in this file.

## [0.1.0] - 2026

### Added
- DICOM Part 10 parser (`src/parse.blood`) supporting Explicit/Implicit VR LE, Explicit VR BE, extended 4-byte VRs, and defined/undefined-length `SQ` sequences.
- Strict safety bounds (`MAX_FILE_BYTES = 256 MiB`, `MAX_NESTING_DEPTH = 32`, `MAX_ELEMENTS = 200,000`, `MAX_RGBA_BYTES = 256 MiB`).
- Uncompressed 8/12/16-bit grayscale (`MONOCHROME1`/`MONOCHROME2`, signed/unsigned, RescaleSlope/Intercept, Window/Level, multi-frame) and 8-bit RGB RGBA8 renderer (`src/pixel.blood`).
- Recursive baseline PHI anonymizer scrubbing group `0010,*` and identifying group `0008` tags (`src/anon.blood`).
- RFC 8259 JSON metadata serializer (`src/json.blood`) and standalone `wasm_dicom` `cdylib` (`wasm/`).
- Unit tests, CI workflow, `JOIN.md`, `docs/ROADMAP.md`, `CONTRIBUTING.md`, and `llms.txt`.
