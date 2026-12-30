# Evidence — Blood Tap 0.2.0 candidate (BGW-01 strict conversion contract)

Recorded 2026-12-30. This candidate lives on the branch
`candidate/bgw-01-strict-tap` of this repo, built from `main` at `d8a2cb1`.
It is **not released and not authorized**: the 0.1.0 build remains the
pinned, MCP-authorized artifact (below). Replacing it is a separate owner
review.

Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30); compiler
binary SHA-256 `94a976eface5c6d2aa6e47ecc67791e0efbd041c6cc01b56c430428855e3d654`.

## The defect (BGW-01)

At 0.1.0, malformed payloads were converted as if valid: `dec-to-hex` on
`not-a-number` printed `0` and exited 0 (`std.text.parse_u64(payload) ?? 0`),
and the sibling converters shared the shape — invalid hex digits and
unknown base64 characters fell back to zero, odd trailing hex was ignored,
unknown units sized to zero, malformed duration parts were skipped. Genuine
zero is valid, so a failure was indistinguishable from a real zero. Three
overflowing inputs did not even fail silently: they trapped (exit 101 on
the CLI, an `unreachable` trap in the wasm). Separately, `bytes-human`
dropped the leading zero of a single-digit hundredths remainder
(1075 bytes printed as `1.4 KiB`).

## What the candidate changes

- Every conversion parses the complete payload against the grammar now
  documented in SPELL.md and refuses with a typed line —
  `TAP refused <conversion>: <reason>`, CLI exit 2 — never a substituted
  zero or empty success. Reasons: `empty-input`, `invalid-digit`,
  `invalid-character`, `odd-length`, `bad-padding`, `invalid-utf8`,
  `unknown-unit`, `malformed`, `overflow`.
- All accumulation is checked: overflowing values and intermediates refuse
  with `overflow` instead of trapping.
- `bytes-human` prints the leading zero (`1.04 KiB`) and computes its
  hundredths without intermediate overflow at any u64 input.
- The base64 decoder's accumulator is masked to the live bits (output
  unchanged; the value no longer grows past the emitted bytes).
- Surfaces changed: `main.blood` (contract, converters, CLI exit status),
  `web/exports.blood` (the wasm envelope now carries the same refusal line;
  this surface has no exit code, the line is the signal). Grammar and
  rounding are documented in SPELL.md; `spell.yaml`, `SKILL.md`,
  `README.md`, `CHANGELOG.md`, `package.blood`, `blood-resource.json`
  carry the candidate's version and contract.
- Conversion sites examined and left, with reasons: `hex_encode` and
  `b64_encode` (total functions — every text input encodes; no refusal
  exists to add); `dec_to_hex` and `secs_duration` (take an already-parsed
  u64; their payload parsing moved to the checked `parse_dec`, their own
  arithmetic cannot overflow); `unit_size` (unchanged table; its zero now
  reads as `unknown-unit` at the `human_bytes` call site instead of
  sizing a result to zero).

## Artifacts

- Candidate CLI binary: 182,592 bytes, SHA-256
  `bbfdfd597a516c51727f9eaa22cdd0ee423241d91b145f1003139584bd860ba1`
- Candidate wasm (`build/tap.wasm`, tracked in this branch): 63,726 bytes,
  SHA-256 `b83a5ed2f0f362ef2e5b622c901a3b7b9c175ab44a394f5cf68b1d7911a04e11`
- Pre-fix head rebuilt for the control runs: CLI 182,272 bytes, SHA-256
  `b471ec137751cd070a2ad8cb8a1d96706336270630afb2fc21cc007bbf76df72` —
  byte-identical to the authorized 0.1.0 binary, so the build is
  reproducible and the control ran against the authorized artifact's own
  bytes. Wasm 61,354 bytes, SHA-256
  `6480fb4f75642060b5a55e33b5479f0033792b057ec5050c9b8f2b6af469e11c`,
  byte-identical to the wasm committed at `d8a2cb1`.

## Receipts

- `blood check` — ok. `blood lint` — 0 findings. `blood test` — 7 of 7
  pass (the 4 cast test blocks adapted to the contract, plus 3 blocks
  covering the refusal grammar, boundaries, and the fractional display).
- Fixture battery — 90 cases (86 grammar fixtures plus the 4 cases named
  in the W1 spec text), each compared byte-exact (stdout and exit code)
  against an independent Python implementation of the documented grammar:
  - CLI: 90/90 match. WASM: 90/90 match (through a Node harness that
    replicates the SanguineOS host shell's `ht_run`/`blood_alloc` calls).
  - MCP: 90/90 match — every fixture sent as a `run_spell` call to an
    unmodified copy of the Grimoire MCP server (`grimoire_mcp.py`) in a
    scratch home whose scratch `authorized.json` pinned the candidate
    digest; the returned body equalled the spell's stdout plus
    `[exit code: N]` in every case. The production server, its
    authorization file, and the operator's bin directory were not used
    and not touched.
  - The protocol's bad-request case agrees on all surfaces:
    `TAP bad request`, exit 2.
- Negative control — the same 90 fixtures against the pre-fix (0.1.0)
  build: CLI 45/90, WASM 45/90. Every refusal fixture fails there (silent
  zero, empty, or garbage output with exit 0; three overflow inputs trap),
  the fractional-display cases fail (`1.4 KiB`, `1.9 KiB`), and the
  u64-maximum `bytes-human` case traps. Every genuinely valid fixture
  passes on both builds — no valid-input behavior changed except the two
  corrected display cases.
- Randomized cross-check — 5,030 cases against the same Python oracle
  (text round-trips through hex and base64, boundary-biased u64s,
  random garbage into every fallible conversion, constructed-valid byte
  sizes and durations): 5,030/5,030 agree, 0 mismatches. An early run
  disagreed on 25 garbage cases; all 25 traced to the oracle, not the
  spell — it had not modelled the protocol's trailing-whitespace trim,
  and the refusal-reason precedence (structural checks before digit
  checks) is now stated in SPELL.md and matched on both sides.
- Authorization controls — through the same scratch server copy: the
  candidate binary staged under the current 0.1.0 pin is refused by
  digest, and the 0.1.0 binary staged under a candidate pin is refused
  by digest. The pin binds the artifact in both directions.

## The authorized artifact is unchanged

- `mcp/authorized.json` in the Grimoire book still pins blood-tap at
  `b471ec137751cd070a2ad8cb8a1d96706336270630afb2fc21cc007bbf76df72`
  (the file's own SHA-256: `eaa8bf645639c98bbf656c70e2a247e1106a8446ae653da06bf69cfa586c54f2`).
- The operator's staged binary (`~/.grimoire-mcp/bin/blood_tap`) and this
  clone's built binary still digest to the same pinned value. Nothing was
  deployed, staged, re-pinned, or merged: `main` in this repo is
  untouched, and the candidate stands on its branch for owner review.
- Independent review: pending, as at the cast.
