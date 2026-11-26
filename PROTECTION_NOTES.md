# Hex — source packaging update (pass 2)

- Admin route remains `/dash/login` (external path unchanged).
- Configuration display names remain `Hex 1` through `Hex 5`.
- Protocol implementation and network-facing behavior are not intentionally changed.

## What changed in this pass
- Ran the decoded application source through `python-minifier` with
  `rename_locals=True, rename_globals=False`:
  - Every local variable inside every function (including the admin
    `login`/`logout` flow and the `_vless_link` / `_trojan_link` /
    `_vmess_link` / `make_all_configs` link-builders) is now a short,
    non-descriptive name.
  - All remaining docstrings, comments, and literal (no-op) expression
    statements were stripped.
  - Whitespace/formatting was collapsed (standard minification).
- Top-level names (function/class names, module-level constants, Flask
  endpoint names) were deliberately **left unrenamed**, because:
  - Flask's `url_for('login')` / `url_for('dashboard')` calls reference
    endpoint names by string, and renaming the underlying function without
    also rewriting those strings would break routing.
  - Environment variable names (`ADMIN_USER`, `ADMIN_PASS`, `SECRET_KEY`,
    `VEGA_*`) must stay stable for deployment compatibility, per `README.md`.
- The re-obfuscated source was re-compressed with zlib, re-encoded with
  Base85, and re-split into the same 6-file interleaved `payload/*.bin`
  layout that `app.py` already expects — `app.py` itself is unchanged.

## Verified
- `python -m py_compile` on the new decoded source.
- Round-trip test: splitting → `app.py`'s own reconstruction algorithm →
  byte-identical source.
- Functional equivalence test against the pre-pass-2 source: `_vless_link`,
  `_trojan_link`, `_vmess_link`, and `get_admin_credentials()` all produce
  identical output; the Flask route table and the `login`/`dashboard`
  endpoint names are unchanged.
- Not tested: actual Docker/Railway deployment, Xray connectivity, Telegram
  bot flow (no telebot/network dependency present in this sandbox).

## Still true from pass 1
- This is **reversible packaging**, not encryption. Anyone with filesystem
  access to `payload/*.bin` and `app.py` can decode the source in a few
  lines of Python (same as before).
- It does not disguise the protocol on the wire, provide DPI evasion, or
  stop a hosting provider from recognizing the service.
- Keep an unobfuscated copy of the source and your deployment secrets in a
  private backup.
