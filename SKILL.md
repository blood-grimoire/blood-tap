# Blood Tap — agent brief

You call this spell by piping a request to the binary `blood_tap`. You never modify the spell.

## Call

```
printf 'tap b64-encode\nfoobar\n' | blood_tap     # -> Zm9vYmFy
printf 'tap secs-duration\n3661\n' | blood_tap    # -> 1h 1m 1s
```

The first line is `tap <conversion>` — the `tap ` prefix is required. The rest of stdin is the payload.

## Output

The one converted value, exit 0. A payload the conversion's grammar refuses prints `TAP refused <conversion>: <reason>` and exits 2 — a refusal is a distinct result, never a zero or an empty value; genuine zero prints as `0` with exit 0. An unknown conversion prints `TAP unknown conversion=<name>` and exits 2; a malformed request prints `TAP bad request` and exits 2.

## Rules for the caller

- One conversion per call. Chain calls if you need two.
- The conversions are exact and small: base64 is RFC 4648, hex is lowercase, durations are `1h 1m 1s` shaped. Do not reformat the output and claim the spell produced it.
- A refusal is a result. Report it as stated.
