# Security & Privacy Policy

## Privacy-First BYOK Architecture

**ŽYREN AI Tutor** is designed to minimize server-side data exposure:

- **API Key Isolation:** Your Google Gemini API key is stored locally in your browser (`sessionStorage`, or `localStorage` only if you explicitly enable "Remember key on this device").
- **Direct Connection:** Voice, vision, and tool requests connect directly from your browser over encrypted TLS/WSS to Google's official Gemini API endpoints.
- **No Source Code Exposure:** The core application source code is maintained in a separate private repository.

---

## Reporting a Vulnerability

If you discover a security vulnerability on `tutor.zyrenframe.com` or within ŽYREN AI Tutor:

1. **Please do NOT disclose it publicly** in a public GitHub Issue.
2. Use GitHub's **Private Vulnerability Reporting** under the **Security** tab of this repository (*Report a vulnerability*).
3. Include clear reproduction steps, affected browser/OS, and potential impact.

We review all security reports promptly and appreciate responsible disclosure.
