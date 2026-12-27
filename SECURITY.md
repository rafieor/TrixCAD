# Security Policy — TrixCAD

## Environment Variables & Secrets
- **Never commit `.env`** or any file containing real API keys, tokens, certificates, or passwords—even while this repository is private.
- Only commit `.env.example` containing placeholder variable names without real secret values.
- `.gitignore` explicitly blocks `.env`, `.env.*`, `*.key`, `*.pem`, `*.p12`, and `secrets/`.

## Reporting a Vulnerability
If you discover a security issue or accidental secret exposure:
1. Revoke/rotate the exposed key immediately.
2. Open a private security advisory or contact the repository owner directly.
