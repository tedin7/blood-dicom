<p align="center">
  <a href="https://tedin7.github.io/lastra/">
    <img src="site/headline.png" alt="lastra — Pure-Blood DICOM Part 10 reader, renderer & anonymizer" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/lastra/">Live Demo</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="skills/lastra/SKILL.md">Agent Skill</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/lastra/actions/workflows/ci.yml"><img src="https://github.com/tedin7/lastra/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/lastra/"><img src="https://bloodpkg.org/badge/tedin7/lastra.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/lastra/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="lastra live demo preview">
    </picture>
  </a>
</p>

Pure-Blood DICOM Part 10 reader, window/level RGBA renderer, and PHI anonymizer, with a standalone WebAssembly (`wasm32-unknown-unknown`) wrapper in `wasm/`.

> Independent community project, not part of Blood. **Not a medical device.**

## Install

```sh
blood pkg add github:tedin7/lastra@v0.1.0
```

Use with a coding agent:

```sh
npx skills add tedin7/lastra
```

Requires zero capabilities (`caps: []`), zero `unsafe`, and zero FFI.

## You need | You write

| You need | You write |
| --- | --- |
| Parse DICOM Part 10 metadata | `let meta = dicom.inspect(bytes)?` |
| Emit RFC 8259 metadata JSON | `let json = dicom.inspect_json(bytes)?` |
| Render slice to RGBA8 | `let img = dicom.render_rgba(bytes, dicom.default_render_options())?` |
| Scrub baseline PHI tags | `let anon = dicom.anonymize_default(bytes)?` |
| Check transfer syntax type | `dicom.classify_transfer_syntax(uid).is_compressed()` |

## Capabilities & Defensive Bounds

- `MAX_FILE_BYTES`: 256 MiB
- `MAX_NESTING_DEPTH`: 32 sequence levels
- `MAX_ELEMENTS`: 200,000 elements
- `MAX_ELEMENT_LENGTH`: 256 MiB
- `MAX_DIMENSION`: 16,384 px per side
- `MAX_PIXELS_PER_FRAME`: 67,108,864 px (8192×8192)
- `MAX_FRAMES`: 4,096
- `MAX_RGBA_BYTES`: 256 MiB

## Supported Features

- **Transfer Syntaxes:** Explicit VR Little Endian (`1.2.840.10008.1.2.1`), Implicit VR Little Endian (`1.2.840.10008.1.2`), Explicit VR Big Endian (`1.2.840.10008.1.2.2`). Compressed syntaxes (JPEG/JPEG2000/RLE/Deflated) inspect cleanly (`is_compressed: true`); pixel rendering returns `DicomError.UnsupportedTransferSyntax`.
- **Value Representations & Sequences:** standard 2-byte VRs, extended 4-byte VRs (`OB`, `OD`, `OF`, `OL`, `OV`, `OW`, `SQ`, `SV`, `UC`, `UN`, `UR`, `UT`, `UV`), defined/undefined-length `SQ` sequences and encapsulated fragments.
- **Metadata & JSON:** extracts patient/study/image geometry/window/rescale tags plus `element_count`, `sequence_count`, `has_pixel_data`, `is_compressed`, serialized with `std.json.Writer`.
- **Pixel Rendering (`RGBA8`):** uncompressed 8/12/16-bit grayscale (`MONOCHROME1`/`MONOCHROME2`, signed/unsigned, `BitsStored`/`HighBit`, `RescaleSlope`/`RescaleIntercept`, Window/Level with auto min/max fallback, multi-frame) and 8-bit RGB (interleaved and planar).
- **PHI Anonymizer:** recursively scrubs group `0010,*` and identifying group `0008` tags (`0050`, `0080`, `0081`, `0082`, `0090`, `0092`, `0094`, `0096`, `1040`, `1048`, `1049`, `1050`, `1052`, `1060`, `1062`, `1070`, `1072`, `1155`), emitting valid Part 10 with recalculated `0002,0000`.

## WebAssembly (`wasm_dicom`)

```sh
blood build wasm_dicom --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dicom.wasm
```

Exports: `alloc`, `dealloc`, `dicom_inspect_json`, `dicom_render_rgba`, `dicom_anonymize`. Error codes: `-1` malformed/bounds, `-2` unsupported transfer syntax, `-3` missing pixel data, `-4` unsupported pixel format, `-5` frame out of range, `-6` image too large, `-7` output buffer too small.

## Build & Test

```sh
blood check --all-errors
blood test --release
blood lint
```

## Limits & Disclaimer

- **Uncompressed pixel data only.** Compressed transfer syntaxes are detected for metadata inspection but not decoded to pixels.
- **Not a medical device.** Not intended for clinical diagnosis, patient care, or regulatory compliance.
- **Anonymization scope.** Baseline tag scrubbing only — not a full DICOM PS3.15 de-identification profile (no UID remapping tables, private-tag auditing, or burned-in pixel text removal).
- Built with pre-alpha Blood (`0.0.19`).

## Help build it

Paste this into your coding agent to pick up an [open issue](https://github.com/tedin7/lastra/issues):

```text
Clone https://github.com/tedin7/lastra, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick one open issue, implement it using synthetic fixtures only (zero caps, zero unsafe, preserve all bounds), verify with `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test --release`, and open a focused PR.
```

See [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE). Developed with AI assistance.
