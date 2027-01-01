# AGENTS.md

This is a Blood workspace (`workspace.blood` with root `dicom` and `wasm/`).

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported package signatures.
- Run `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test --release` after edits.
- Optional WASM check: `blood build wasm_dicom --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dicom.wasm`.
- Keep `dicom` at `caps: []` with zero `unsafe` and zero FFI. Never weaken defensive bounds (`MAX_FILE_BYTES`, `MAX_NESTING_DEPTH`, `MAX_ELEMENTS`, `MAX_RGBA_BYTES`) and always preserve the non-medical-device disclaimer.
