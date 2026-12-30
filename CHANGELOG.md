# Changelog

## 0.2.0 — candidate, 2026-12-30 (BGW-01; not released, not authorized)

- Strict conversion contract: every conversion parses the complete payload against its documented grammar and returns a typed refusal (`TAP refused <conversion>: <reason>`, exit 2) instead of substituting zero or an empty success. Checked arithmetic throughout — overflowing values and intermediates refuse instead of trapping. `bytes-human` fractional display corrected (a single-digit hundredths remainder prints with its leading zero: `1.04 KiB`, not `1.4 KiB`) and computed without intermediate overflow.
- This candidate lives on the branch `candidate/bgw-01-strict-tap`. The 0.1.0 build remains the pinned, MCP-authorized artifact; this candidate holds no authorization, and replacing the authorized artifact is a separate owner review. Candidate receipts: `evidence/CANDIDATE-BGW-01-RECEIPTS.md`.

## 0.1.0 — 2026-12-25

- The spell enters the book. Stdio conversions: hex, base64 (RFC 4648), decimal/hex, human bytes, durations.
- Later in 0.1.0: the web surface — the spell's core as a zero-import wasm module for SanguineOS Wave 1.
- The retrofit (2026-12-27, Milestone 3) adds the Phase 0 anatomy: spell.yaml, SPELL.md, SKILL.md, SECURITY.md, fixtures, evidence. Documentation and evidence only; no behavior changed.
