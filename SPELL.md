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
- The spell converts the payload it is given; it does not validate that the payload suits the conversion beyond the converter's own rules.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits. The spell holds the whole input in memory.

## The web surface

The repo also carries the spell's core as a zero-import wasm module (`web/`, built by `build.sh`) for the SanguineOS Wave 1 Hand Tools — the same conversion code, a second surface. The wasm surface is exercised by the site's 31/31 tool proofs; the CLI receipts in evidence/ are the spell's own.
