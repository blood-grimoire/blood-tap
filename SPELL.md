# Blood Tap — the spell

**Status:** Cast

## Purpose

Conversion: wake a spent resource and convert it into a universal one. A Stdio-only tap between the forms agents constantly fumble — the first line names the conversion, the rest of stdin is the payload, one converted value comes back.

## Protocol

The first line of standard input is `tap <conversion>`. Everything after the first newline is the payload (trailing whitespace trimmed). The spell prints the one converted value and exits 0.

| Conversion | Example |
|---|---|
| `hex-encode` / `hex-decode` | `hello` <-> `68656c6c6f` |
| `b64-encode` / `b64-decode` | `foobar` <-> `Zm9vYmFy` (RFC 4648) |
| `dec-to-hex` / `hex-to-dec` | `255` <-> `ff` |
| `bytes-human` | `1536` -> `1.5 KiB` |
| `human-bytes` | `1.5 KiB` -> `1536` |
| `secs-duration` | `3661` -> `1h 1m 1s` |
| `duration-secs` | `1h 1m 1s` -> `3661` |

## Failure modes

- An unknown conversion is refused by name: `TAP unknown conversion=<name>`, exit 2.
- A request whose first line does not start with `tap ` returns `TAP bad request`, exit 2.
- A payload the conversion's grammar refuses returns `TAP refused <conversion>: <reason>`, exit 2. A refusal is never a substituted zero or an empty success, and genuine zero (`0`, `0 B`, `0s`) remains a valid, distinguishable result. Reasons: `empty-input`, `invalid-digit`, `invalid-character`, `odd-length`, `bad-padding`, `invalid-utf8`, `unknown-unit`, `malformed`, `overflow`.

## The conversion grammars

Each conversion parses the complete payload before producing a value. Structural checks (length, padding, unit) precede digit checks when a payload breaks the grammar in more than one way.

- Decimal (the payload of `dec-to-hex`, `bytes-human`, `secs-duration`): one or more ASCII digits, value within u64. No sign, no whitespace. Leading zeros are digits.
- `hex-to-dec`: an optional lowercase `0x` prefix, then one or more hex digits of either case, value within u64.
- `hex-decode`: an even number of hex digits; the decoded bytes must be valid UTF-8 text. Empty input decodes to empty.
- `b64-decode`: base64 alphabet characters with an optional `=` suffix of one or two completing a 4-character group; without a suffix the length mod 4 must be 0, 2 or 3. Pad bits are not checked. The decoded bytes must be valid UTF-8 text. Empty input decodes to empty.
- `human-bytes`: `<mantissa>[ <unit>]` — digits with an optional `.` and one to three fraction digits; unit `B`, `KiB`, `MiB`, `GiB` or `TiB` (case-sensitive), defaulting to `B`. The result is `floor((whole * 1000 + frac) * unit / 1000)` — a fractional byte below one whole byte truncates toward zero. All arithmetic is checked against u64.
- `bytes-human`: hundredths of the largest fitting unit, floored, with a trailing zero trimmed and a leading zero kept (`1.04 KiB`); computed without intermediate overflow at any u64 input.
- `duration-secs`: one or more `<digits><unit>` parts joined by single spaces; unit `h`, `m` or `s`. Parts may repeat and appear in any order; the total is checked against u64.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits. The spell holds the whole input in memory.

## The web surface

The repo also carries the spell's core as a zero-import wasm module (`web/`, built by `build.sh`) for the SanguineOS Wave 1 Hand Tools — the same conversion code, a second surface. The wasm surface is exercised by the site's 31/31 tool proofs; the CLI receipts in evidence/ are the spell's own.
