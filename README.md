> **Moved.** This guard is now `shroud` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# shroud

**Secrets redacted before they reach logs — plaintext credential leakage proven blocked both ways in CI.**

Logging a whole request or event object is convenient and dangerous: passwords,
API keys, tokens, card numbers and session cookies land in plaintext logs — which
are copied, shipped to third parties and kept for years. `shroud` redacts
sensitive fields by key (recursively) before anything is formatted, and proves
both directions on every push.

```
format_unsafe({password, auth:{api_key}, items:[{card_number}]})  ─► secrets in the clear  → LEAK (the risk)
format_safe(  same event)                                          ─► ***REDACTED***         → MASKED (incl. nested)
format_safe(  …).user / .items[1].sku                              ─► survive intact          → OK
redact({"Authorization": …})                                        ─► masked (case-insensitive) → OK
```

## How it works

[`shroud.py`](shroud.py):

- **`redact(obj, sensitive)`** — returns a deep copy where any dict value whose
  key (case-insensitively) is in the sensitive set is replaced with
  `***REDACTED***`. It recurses into nested dicts and lists, and does **not**
  mutate the original object.
- **`format_safe(event, sensitive)`** — serializes the redacted event to JSON.
- **`format_unsafe`** — serializes verbatim, included only to demonstrate the
  leak in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_redact.sh
```

Expected tail:

```
 shroud secret redaction: 13 passed, 0 failed
```

## Layout

```
shroud.py            redact (deep, by key) + format_safe (redacted) + format_unsafe (the demo)
tests/test_shroud.py the two-way proof (secrets leak verbatim, then masked incl. nested; benign fields survive)
tests/run_redact.sh  runs it in a pinned Python image
.github/workflows/   CI: the redaction proof + shellcheck
```

## Limits (what this does and does not prove)

- **Key-based redaction misses secrets in free text.** A token pasted into a
  `message` or URL field won't match a key; pair this with pattern-based
  scrubbing (regex for `Bearer …`, card/JWT shapes) and, better, never put
  secrets in free-text fields.
- **Redact at the boundary, allowlist what you log.** The most robust approach is
  to log an explicit allowlist of fields rather than dumping whole objects;
  `shroud` is the safety net for when objects are logged.
- **Also keep it out of the line itself.** Combine with log-injection escaping
  (see the companion `scribe` repo) and structured logging, and set log
  retention/access controls — redaction reduces, but does not remove, the value
  of a leaked log.
- **`format_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
