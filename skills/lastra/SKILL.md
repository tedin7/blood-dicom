---
name: lastra
description: Use when working with `lastra` (`dicom`, tedin7/lastra) — the pure-Blood DICOM Part 10 reader, Window/Level RGBA8 renderer, recursive PHI anonymizer, and standalone WebAssembly cdylib.
---

# lastra — Pure-Blood DICOM Part 10 Reader, Renderer & Anonymizer

`lastra` (`dicom`, `v0.1.0`) is a zero-capability (`caps: []`), zero-`unsafe` DICOM Part 10 parser, Window/Level RGBA8 renderer, and baseline PHI anonymizer with a standalone `wasm_dicom` `cdylib`.

> Not a medical device — not intended for clinical diagnosis, patient care, or regulatory compliance.

## Install

```sh
blood pkg add github:tedin7/lastra@v0.1.0
```

Required capabilities: `caps: []` (none).

## Inspect Live Signatures

```sh
blood map --sig
```

## Key API (`namespace dicom`)

- `dicom.inspect(bytes)?` — parse DICOM Part 10 metadata (Explicit/Implicit VR LE, Explicit VR BE, extended VRs, nested `SQ`)
- `dicom.inspect_json(bytes)?` — RFC 8259 JSON summary via `std.json.Writer`
- `dicom.render_rgba(bytes, opts)?` — render uncompressed 8/12/16-bit grayscale (`MONOCHROME1`/`MONOCHROME2`, signed/unsigned, rescale, Window/Level, multi-frame) or 8-bit RGB to RGBA8
- `dicom.default_render_options()` — default `RenderOptions`
- `dicom.anonymize_default(bytes)?` — scrub group `0010,*` and identifying group `0008` tags recursively, emitting valid Part 10 with recalculated `0002,0000`

## Safety Bounds

- `MAX_FILE_BYTES = 256 MiB`, `MAX_NESTING_DEPTH = 32`, `MAX_ELEMENTS = 200,000`, `MAX_ELEMENT_LENGTH = 256 MiB`
- `MAX_DIMENSION = 16,384 px`, `MAX_PIXELS_PER_FRAME = 67,108,864 px`, `MAX_FRAMES = 4,096`, `MAX_RGBA_BYTES = 256 MiB`

## Verification

1. `blood check --all-errors`
2. `BLOOD_NO_VERDICT_CACHE=1 blood test --release`
3. `blood lint`
4. `blood build wasm_dicom --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dicom.wasm`
