# Security Policy

## Client-Side Isolation Model
**play-js-games** executes strictly client-side with zero backend servers, databases, or user credentials.

* **Iframe Sandboxing:** Standalone game modules run inside isolated frames with overridden blocking dialogs (`alert`, `confirm`, `prompt`) and controlled message forwarding.
* **Zero External Dependencies:** 100% first-party HTML5/CSS3/ES6+ eliminates third-party supply-chain or CDN script risks.
* **Input Sanitization:** Local display handles reject special characters, emails, and HTML injection patterns.

## Reporting a Vulnerability
If you discover a sandbox escape, XSS issue, or browser freeze bug, please open an issue in this repository with steps to reproduce and your browser/OS details.
