# Contributing to `blood-dicom`

Thanks for contributing to `blood-dicom`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/parse.blood` | DICOM Part 10 parser supporting Explicit/Implicit VR LE, Explicit VR BE, extended length VRs, and nested defined/undefined-length `SQ` sequences. |
| `src/pixel.blood` | Uncompressed 8/12/16-bit grayscale (`MONOCHROME1`/`MONOCHROME2`, signed/unsigned, RescaleSlope/Intercept, Window/Level, multi-frame) and 8-bit RGB renderer. |
| `src/anon.blood` | Recursive PHI anonymizer scrubbing group `0010,*` and identifying group `0008` tags while recalculating `0002,0000` group length. |
| `src/json.blood / src/dicom.blood` | RFC 8259 metadata JSON serializer (`std.json.Writer`) and public API. |
| `wasm/src/wasm_dicom.blood` | Standalone `wasm32-unknown-unknown` exports (`dicom_inspect_json`, `dicom_render_rgba`, `dicom_anonymize`). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI; defensive bounds on all inputs; optional wasm_dicom cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
