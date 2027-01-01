# blood-dicom

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-dicom.svg)](https://bloodpkg.org/pkg/tedin7/blood-dicom/)

[![CI](https://github.com/tedin7/blood-dicom/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-dicom/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood DICOM Part 10 reader, window/level RGBA renderer, and PHI anonymizer, with a standalone WebAssembly (`wasm32-unknown-unknown`) wrapper in `wasm/`.

> Independent community project, not part of Blood.

## Installation

```sh
blood pkg add github:tedin7/blood-dicom@v0.1.0
```

## Capabilities & Safety

- Pure library (`dicom`) requires `caps: []` and uses zero `unsafe` code.
- Defensive bounds on all untrusted binary inputs:
  - `MAX_FILE_BYTES`: 256 MiB
  - `MAX_NESTING_DEPTH`: 32 sequence levels
  - `MAX_ELEMENTS`: 200,000 elements
  - `MAX_ELEMENT_LENGTH`: 256 MiB
  - `MAX_DIMENSION`: 16,384 px per side
  - `MAX_PIXELS_PER_FRAME`: 67,108,864 px (8192×8192)
  - `MAX_FRAMES`: 4,096
  - `MAX_RGBA_BYTES`: 256 MiB

## Supported Features

### Transfer Syntaxes
- Explicit VR Little Endian (`1.2.840.10008.1.2.1`)
- Implicit VR Little Endian (`1.2.840.10008.1.2`)
- Explicit VR Big Endian (`1.2.840.10008.1.2.2`)
- Compressed transfer syntaxes (JPEG/JPEG2000/RLE/Deflated/etc.): metadata inspection succeeds (`is_compressed: true`), while pixel rendering returns `DicomError.UnsupportedTransferSyntax`.

### Value Representations & Sequences
- Standard 2-byte explicit length VRs.
- Extended 4-byte explicit length VRs: `OB`, `OD`, `OF`, `OL`, `OV`, `OW`, `SQ`, `SV`, `UC`, `UN`, `UR`, `UT`, `UV`.
- Defined-length and undefined-length (`0xFFFFFFFF`) sequences (`SQ`) and items (`FFFE,E000`, `FFFE,E00D`, `FFFE,E0DD`), plus encapsulated pixel fragment parsing.

### Metadata & JSON Serialization
Extracts `PatientName`, `PatientID`, `PatientBirthDate`, `PatientSex`, `StudyDate`, `Modality`, `StudyDescription`, `SeriesDescription`, `InstitutionName`, `TransferSyntaxUID`, `Rows`, `Columns`, `BitsAllocated`, `BitsStored`, `HighBit`, `PixelRepresentation`, `SamplesPerPixel`, `PlanarConfiguration`, `PhotometricInterpretation`, `WindowCenter`, `WindowWidth`, `RescaleSlope`, `RescaleIntercept`, `NumberOfFrames`, plus `element_count`, `sequence_count`, `has_pixel_data`, and `is_compressed`.

JSON output is serialized with `std.json.Writer` (RFC 8259 string escaping; non-finite floats emitted as `null`).

### Pixel Rendering (`RGBA8`)
- Uncompressed 8-bit, 12-bit (both packed 12-bit and 12-in-16-bit), and 16-bit grayscale:
  - `MONOCHROME1` (inverted) and `MONOCHROME2`
  - Signed and unsigned (`PixelRepresentation` 0/1), respecting `BitsStored` and `HighBit`
  - `RescaleSlope` and `RescaleIntercept`
  - Configurable `WindowCenter` / `WindowWidth`, falling back to DICOM tag values or automatic min/max when width `<= 0`
  - Multi-frame selection (`RenderOptions.frame`)
- Uncompressed 8-bit RGB (`SamplesPerPixel == 3`), interleaved (`PlanarConfiguration == 0`) and planar (`PlanarConfiguration == 1`).

### PHI Anonymizer
Scrubs/replaces identifying tags recursively across top-level elements and nested `SQ` sequences:
- Entire patient group `0010,*` (`0010,0010` → `patient_name`, `0010,0020` → `patient_id`, `0010,0030` cleared when `replace_dates` is true, all other `0010,*` cleared/emptied)
- Group `0008` identifying tags: `0050`, `0080` (replaced with `institution_name`), `0081`, `0082`, `0090`, `0092`, `0094`, `0096`, `1040`, `1048`, `1049`, `1050`, `1052`, `1060`, `1062`, `1070`, `1072`, `1155`

Emits a valid DICOM Part 10 byte stream with a 128-byte zero preamble, `"DICM"` magic, Explicit VR LE group `0002` with recalculated `0002,0000` group length, even-length VR-appropriate padding on every element, and dataset preserved in its original transfer syntax.

## Usage

Add the package to `package.blood` (replace tag with a published release tag):

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "dicom", source: .Git { url: "https://github.com/tedin7/blood-dicom", tag: "v0.1.0" }, caps: [] }
    ]
}
```

Example:

```blood
let meta = dicom.inspect(bytes)?
let json = dicom.inspect_json(bytes)?
let img = dicom.render_rgba(bytes, dicom.default_render_options())?
let anon = dicom.anonymize_default(bytes)?
```

## WebAssembly (`wasm_dicom`)

Build the standalone `wasm32-unknown-unknown` cdylib (zero host imports):

```sh
blood build wasm_dicom --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dicom.wasm
```

Exports:
- `alloc(size: u32) -> ptr` (16-byte aligned, returns `0` on failure or `size == 0`)
- `dealloc(ptr, size: u32)`
- `dicom_inspect_json(in_ptr, in_len, out_ptr, out_len) -> i32`
- `dicom_render_rgba(in_ptr, in_len, frame, wc, ww, out_rgba_ptr, out_rgba_len, out_dims_ptr, out_dims_len) -> i32`
- `dicom_anonymize(in_ptr, in_len, out_ptr, out_len) -> i32`

Return values `>= 0` are byte counts written. Negative values are error codes:
- `-1`: parse / malformed / bounds error
- `-2`: unsupported (compressed or unknown) transfer syntax
- `-3`: missing pixel data
- `-4`: unsupported pixel format
- `-5`: frame out of range
- `-6`: image too large
- `-7`: output buffer too small (`dicom_render_rgba` still writes `[width, height]` to `out_dims` when space allows)

In JavaScript, treat returned pointers as unsigned (`ptr >>> 0`) and recreate typed-array views after any allocation that may grow `memory.buffer`.

## Build & Test

```sh
blood check --all-errors
blood test --release
blood lint
blood build wasm_dicom --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dicom.wasm
```

## Limits & Disclaimer

- **Uncompressed pixel data only.** Compressed transfer syntaxes (JPEG, JPEG 2000, RLE, Deflated, etc.) are detected for metadata inspection but cannot be decoded to pixels.
- **Not a medical device.** This library is **not** intended for clinical diagnosis, patient care, or regulatory compliance.
- **Anonymization scope.** The anonymizer scrubs a well-defined baseline set of identifying tags; it does not perform full DICOM PS3.15 de-identification profiles, UID remapping tables, private-tag auditing, or burned-in pixel text removal. Always validate outputs for your privacy requirements.
- Built with pre-alpha Blood (`0.0.19`); APIs may change before Blood 1.0.

## License

MIT — see [LICENSE](LICENSE).

## Notes

Developed with AI assistance.
