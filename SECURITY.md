# Security Policy

## Reporting a Vulnerability

Report security issues privately via GitHub Security Advisories:

https://github.com/tedin7/lastra/security/advisories/new

Include a minimal synthetic DICOM reproducer (never send real patient PHI!) and your Blood toolchain version.

## Scope & Disclaimer

- `dicom` requires `caps: []`, zero `unsafe`, and zero FFI.
- Enforces strict bounds against malformed or adversarial files: `MAX_FILE_BYTES = 256 MiB`, `MAX_NESTING_DEPTH = 32`, `MAX_ELEMENTS = 200,000`, `MAX_ELEMENT_LENGTH = 256 MiB`, `MAX_DIMENSION = 16,384`, `MAX_PIXELS_PER_FRAME = 67,108,864`, `MAX_FRAMES = 4,096`, `MAX_RGBA_BYTES = 256 MiB`.
- **Not a medical device.** Do not rely on `lastra` for clinical care or full DICOM PS3.15 regulatory de-identification.
- Highest-priority reports: parser panics/DoS, sequence nesting bypasses, integer overflows in pixel buffer sizing, or missed group `0010,*` PHI tags during anonymization.
