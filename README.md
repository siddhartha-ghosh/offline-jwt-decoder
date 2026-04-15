# ⚡ Offline JWT Decoder

A lightweight, single-file JWT decoder and verifier that runs entirely in your browser — no server, no dependencies, no data ever leaves your machine.

---

## Why offline?

Popular online tools like [jwt.io](https://jwt.io) or [jwt.ms](https://jwt.ms) are convenient, but they come with a risk: **your token is sent to a third-party server** the moment you paste it. JWTs issued in production environments often carry sensitive claims — user identities, roles, email addresses, internal service scopes, or session metadata. Pasting those tokens into an external website means:

- The token content is transmitted over the network and processed on a remote server.
- You have no control over logging, caching, or analytics on that server.
- It may violate your organisation's data handling or compliance policies (GDPR, HIPAA, SOC 2, etc.).

This tool decodes and verifies JWTs **100% client-side**, using only built-in browser APIs. Nothing is transmitted anywhere. You can even disconnect from the internet before using it.

---

## Features

| Feature | Details |
|---|---|
| Live decoding | Decodes the token on every keystroke — no button to click |
| Colour-coded output | Header, Payload, and Signature each have a distinct colour |
| JSON syntax highlighting | Keys, strings, numbers, booleans, and nulls are colour-coded |
| Expiry indicator | Shows a `VALID` or `EXPIRED` badge when an `exp` claim is present |
| Signature verification | HMAC-SHA256 (HS256) verification via the browser's Web Crypto API |
| Zero dependencies | Pure HTML + CSS + vanilla JS — one file, nothing to install |

---

## How to run

No build step, no package manager, no server required.

**Option 1 — open directly in your browser**

```
# Clone or download the repository, then:
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or simply drag `index.html` into any modern browser window.

**Option 2 — serve locally** *(optional, e.g. if you prefer an http:// origin)*

```bash
# Python 3
python -m http.server 8080

# Node.js (npx, no install needed)
npx serve .
```

Then open `http://localhost:8080` in your browser.

**Browser support:** any modern browser with Web Crypto API support (Chrome 37+, Firefox 34+, Safari 11+, Edge 79+).

---

## Usage

1. Paste your JWT into the input field — the token is decoded instantly.
2. Inspect the **Header**, **Payload**, and **Signature** panels.
3. Check the expiry badge next to the Payload title (`VALID` / `EXPIRED`).
4. To verify the signature, type your HMAC secret into the verification field at the bottom.

---

## Project structure

```
index.html   ← the entire application (HTML + CSS + JS in one file)
README.md
```

---

## Author

Siddhartha Ghosh - Personal project.

> **AI Acknowledgement** — The overall concept and requirements were defined by the author; AI assistant was used to accelerate implementation, refine the UI, and improve code organisation.
