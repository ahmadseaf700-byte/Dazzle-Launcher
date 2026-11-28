# Security Policy

## Scope
Security reports may concern Dazzle Launcher, Dazzle Mobile, or Dazzle Desktop.

## Reporting
Do not publish passwords, access tokens, private keys, personal data, or exploitable vulnerability details in public issues. Use GitHub private vulnerability reporting where enabled. Otherwise contact maintainers privately through a verified channel.

## Secret handling
- Never commit OAuth credentials, API secrets, signing keys, keystores, passwords, or session tokens.
- Do not include tokens in logs, screenshots, crash reports, settings exports, or sync payloads.
- Use each platform's secure credential storage.
- Rotate exposed credentials; deleting them from the latest commit alone is insufficient.

## Authentication
Use supported official account authentication and verify the Minecraft profile and entitlement. Never collect Microsoft passwords directly or imitate an official sign-in screen.

## Third-party code
Preserve upstream notices and comply with the licenses of copied or modified code and assets. Review security fixes in upstream dependencies responsibly.
