<img src="assets/icon.svg" width="64" height="64" alt="">

# Msgvault search

Created in [T3 Code](https://t3.codes).

Private Raycast extension that searches the msgvault archive.

- Type a Gmail-like query (`from:`, `subject:`, `has:attachment`, `newer_than:30d`, …).
- **Enter** on an email exports it with `msgvault export-eml` and opens the `.eml` in Mail.
- **Enter** on an iMessage/SMS result opens it in the msgvault web UI.

Expects `msgvault` at `/opt/homebrew/bin/msgvault`.

## Development

```bash
npm install
npm run dev   # ray develop: loads the extension into Raycast
```
