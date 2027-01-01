# Roadmap — `blood-dicom`

> Pure-Blood DICOM Part 10 reader, Window/Level RGBA8 renderer, and PHI anonymizer (plus WebAssembly cdylib).

## What It Does Today

- Zero-capability (`caps: []`), zero-`unsafe` DICOM Part 10 parser with strict bounds (256 MiB file, 32 nesting depth, 200k elements, 16,384 px max dim).
- Uncompressed 8/12/16-bit grayscale and 8-bit interleaved/planar RGB rendering to RGBA8.
- Recursive baseline anonymizer covering patient group `0010,*` and identifying group `0008` tags.
- Includes non-medical-device disclaimer and standalone `wasm_dicom` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI; defensive bounds on all inputs; optional wasm_dicom cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/parse.blood` | DICOM Part 10 parser supporting Explicit/Implicit VR LE, Explicit VR BE, extended length VRs, and nested defined/undefined-length `SQ` sequences. |
| `src/pixel.blood` | Uncompressed 8/12/16-bit grayscale (`MONOCHROME1`/`MONOCHROME2`, signed/unsigned, RescaleSlope/Intercept, Window/Level, multi-frame) and 8-bit RGB renderer. |
| `src/anon.blood` | Recursive PHI anonymizer scrubbing group `0010,*` and identifying group `0008` tags while recalculating `0002,0000` group length. |
| `src/json.blood / src/dicom.blood` | RFC 8259 metadata JSON serializer (`std.json.Writer`) and public API. |
| `wasm/src/wasm_dicom.blood` | Standalone `wasm32-unknown-unknown` exports (`dicom_inspect_json`, `dicom_render_rgba`, `dicom_anonymize`). |

## How We're Expanding It

### Additional Pixel Formats

- Explore uncompressed RLE Lossless (`1.2.840.10008.1.2.5`) decoding first (small pure-Blood decoder) before heavier codecs.
- Support `PALETTE COLOR` photometric interpretation if needed for ultrasound/secondary capture fixtures.

### Anonymization Profile Coverage

- Document mapping against DICOM PS3.15 Basic Profile tags and add optional UID remapping helper table (caller-supplied salt/map).
- Warn explicitly when private odd-group tags are present during anonymization.

### Conformance & Robustness

- Expand synthetic tests for Implicit VR LE sequences, `MONOCHROME1` inversion, negative `RescaleIntercept`, and truncated pixel data.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-dicom/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-dicom/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
