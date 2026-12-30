<p align="center"><img src="assets/logo.png" alt="Blood Tap" width="280"></p>

# Blood Tap

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — feed it a form, it hands back another, and it can do nothing else.

Conversion: wake a spent resource and convert it into a universal one. A Stdio-only tap between the forms agents constantly fumble — first line names the conversion, the rest of stdin is the payload, one converted value comes back.

| Conversion | Example |
|---|---|
| `hex-encode` / `hex-decode` | `hello` <-> `68656c6c6f` |
| `b64-encode` / `b64-decode` | `foobar` <-> `Zm9vYmFy` (RFC 4648) |
| `dec-to-hex` / `hex-to-dec` | `255` <-> `ff` |
| `bytes-human` | `1536` -> `1.5 KiB` |
| `human-bytes` | `1.5 KiB` -> `1536` |
| `secs-duration` | `3661` -> `1h 1m 1s` |
| `duration-secs` | `1h 1m 1s` -> `3661` |

Unknown conversions are refused by name, exit 2. A payload a conversion's grammar refuses returns `TAP refused <conversion>: <reason>`, exit 2 — never a substituted zero or an empty success.

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **4/4** (including the full RFC 4648 base64 vector set)
- Cross-check: **200 random strings** — base64 and hex agree with Python's stdlib in both directions; bases, sizes, and durations verified at the CLI

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
