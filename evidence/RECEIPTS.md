# Evidence — Blood Tap

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 4 of 4 pass, including the full RFC 4648 base64 vector set.
- Binary: `blood_tap`, 182,272 bytes, native ELF.
- Fixtures: `fixtures/b64.txt` (`tap b64-encode` / `foobar`) → `Zm9vYmFy`; `fixtures/duration.txt` (`tap secs-duration` / `3661`) → `1h 1m 1s`; `tap nonsense` → `TAP unknown conversion=nonsense`, exit 2; a first line without the `tap ` prefix → `TAP bad request`, exit 2.
- Independent implementation: at the cast, 200 random strings — base64 and hex agreed with Python's stdlib in both directions; bases, sizes, and durations verified at the CLI.
- Independent review: pending. The spell stands at Cast, not Verified.
