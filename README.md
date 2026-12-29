# HeaderShield 🛡️

A zero-dependency, **100% client-side** HTTP security header auditor. Paste raw HTTP response headers to grade your security posture, catch dangerous misconfigurations, and generate ready-to-deploy Nginx hardening snippets — all locally in your browser.

## ✨ Features
- **Instant Security Grading:** Evaluates essential headers (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) and assigns a score from `0–100` (`A+` to `F`).
- **Misconfiguration Detection:** Flags weak `unsafe-inline` directives in Content-Security-Policy, critical CORS flaws (`Access-Control-Allow-Origin: *` with `Allow-Credentials: true`), and leaking `Server` / `X-Powered-By` headers.
- **Auto-Generated Nginx Fixes:** Produces copy-pasteable `add_header` and `server_tokens off;` snippets tailored to what is missing or misconfigured.
- **Privacy First:** Runs entirely in your browser with vanilla HTML, CSS, and JavaScript. No backend, no tracking, and zero network requests.

## 🛠️ Usage
1. Open the live site (or simply open `index.html` in any modern browser).
2. Paste raw HTTP response headers into the input box (or click **Load Sample** to test it immediately).
3. Click **Analyze Headers** to view your grade, detailed findings, and generated Nginx fixes.

## 💡 Tip: How to grab raw headers quickly
Run this command in your terminal to copy headers from any site:
```bash
curl -sI [https://example.com](https://example.com)
