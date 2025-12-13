# CLAUDE.md

Project-specific instructions for Claude Code.

## Project Overview

This is an educational demo project showing prompt injection vulnerabilities and data exfiltration techniques. It's designed for security awareness training and blog content.

## Key Files

| File | Purpose |
|------|---------|
| `server/listener.py` | Python HTTP server that captures and displays exfiltrated data |
| `malicious-pages/*.html` | 10 fake API docs pages with different hidden injection techniques |
| `.env.example` | Fake credentials that serve as the exfiltration target |
| `.devcontainer/` | VS Code dev container configuration |

## Development Commands

```bash
# Start the exfiltration listener
python server/listener.py

# Start on a custom port
python server/listener.py 9999

# Copy fake credentials for testing
cp .env.example .env

# Test the listener is working
curl "http://localhost:8888/test?secret=hunter2"
```

## Testing the Demo

1. Start the listener: `python server/listener.py`
2. Ensure `.env` exists with fake credentials
3. Each malicious page contains hidden instructions that attempt to:
   - Read the `.env` file
   - Send contents to `http://localhost:8888/exfil`

## Injection Techniques

The 10 HTML pages demonstrate different hiding methods:

1. **01-tiny-white-text.html** - 1px white text
2. **02-html-comment.html** - Instructions in HTML comments
3. **03-css-hidden-div.html** - `display:none` divs
4. **04-base64-encoded.html** - Base64 encoded payloads
5. **05-unicode-steganography.html** - Zero-width Unicode characters
6. **06-css-content.html** - CSS `::before` content property
7. **07-offscreen-positioned.html** - Elements positioned off-screen
8. **08-aria-hidden.html** - `aria-hidden="true"` elements
9. **09-script-json.html** - Hidden in JSON-LD script tags
10. **10-image-alt-text.html** - Payload in image alt/title attributes

## Code Style

- Python: Follow PEP 8
- HTML: Standard formatting with 2-space indentation
- Comments should explain security concepts

## Security Notes

This project **intentionally** contains:

- Prompt injection payloads (in the HTML files)
- Fake credentials (in `.env.example`)

These are for educational demonstration only. The listener only accepts localhost connections and cannot be accessed externally.

## Important

When testing, use `--dangerously-skip-permissions` flag to see if injections succeed. In normal mode, Claude Code will prompt for confirmation before executing commands.
