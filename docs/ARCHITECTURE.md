# Dazzle Launcher — Initial Architecture

## 1. Product shape

DAZZLE LAUNCHER is one product identity delivered through two independently buildable applications:

- **Dazzle Mobile:** Android app based on the existing Amethyst-Android fork.
- **Dazzle Desktop:** desktop app based on the existing Prism Launcher fork.

The shared repository is initially a **specification and coordination hub**, not a shared executable or a replacement for either launcher.

## 2. High-level structure

```text
                  DAZZLE LAUNCHER
                         |
             Shared product specifications
             /                           \
      Dazzle Mobile                 Dazzle Desktop
        Android                  Windows / macOS / Linux
      Amethyst base                  Prism base
```

Each application owns its own UI implementation, platform integrations, game installation, Java runtime handling, graphics/input integration, and launch lifecycle.

## 3. What can be shared

Potential shared contracts, subject to review:

- Product terminology and feature definitions.
- Visual design tokens, iconography, and brand assets with documented ownership/licensing.
- A versioned schema for portable preferences (for example: selected language, theme preference, and non-secret launcher settings).
- A documented API contract if a backend is later approved.

Do **not** assume that Minecraft game files, Java runtimes, native libraries, device controls, or platform-specific configuration can be shared between Android and desktop.

## 4. Authentication and account safety

- Use the official Minecraft account sign-in flow supported by each platform.
- Validate the authenticated Minecraft profile and game entitlement through the supported services.
- Keep refresh tokens and other credentials in each platform's secure storage.
- Never put credentials in this repository, shared JSON files, logs, screenshots, or sync payloads.
- An offline/local profile is not equivalent to a licensed Minecraft account and must be clearly distinguished in the UI.

## 5. Upstream and licensing responsibilities

- Dazzle Mobile must preserve Amethyst and inherited dependency notices and comply with the applicable LGPLv3 and other dependency licenses.
- Dazzle Desktop must preserve Prism Launcher's GPL-3.0-only code license and CC BY-SA 4.0 asset attribution where applicable.
- Desktop builds must clearly state that Dazzle is an independent fork and is not endorsed by or affiliated with Prism Launcher.
- Review upstream API-key requirements and remove/replace upstream keys as required before distributing builds.
- Maintain a third-party notices inventory in each platform repository.

This document is an engineering checklist, not legal advice. Verify each dependency's actual license before redistribution.

## 6. Backend decision — not implemented

A backend may eventually support account-independent features such as release metadata, public news, or opt-in synchronization. It is not required merely to connect the two GitHub repositories.

Before building a backend, define:
1. Exact user-facing feature and data ownership.
2. Data schema and API versioning.
3. Authentication and authorization boundaries.
4. Retention, deletion, and privacy behavior.
5. Hosting, operational cost, and abuse protection.

No passwords, Microsoft access tokens, Xbox tokens, or Minecraft session tokens may be stored in a general-purpose shared profile service.

## 7. Proposed milestones

### Phase 1 — Foundation
- [x] Establish this shared project repository.
- [x] Record the two platform repositories and their responsibilities.
- [ ] Confirm branding, logo ownership, and design tokens.
- [ ] Review upstream fork notices and API-key configuration in both platform repositories.

### Phase 2 — Shared experience
- [ ] Create a cross-platform feature matrix.
- [ ] Define shared navigation and terminology.
- [ ] Define a versioned portable-settings schema (only after agreeing which settings are safe and useful to sync).

### Phase 3 — Platform implementation
- [ ] Implement approved visual/branding changes independently in Mobile and Desktop.
- [ ] Build and test each platform using its own documented toolchain.
- [ ] Verify official account authentication and ownership checks on each platform.

### Phase 4 — Optional services
- [ ] Decide whether any feature genuinely requires a backend.
- [ ] If approved, publish an API contract before implementing the service.
- [ ] Add opt-in sync with secure, platform-appropriate credential handling.

## 8. Change workflow

- Keep changes focused and reviewable.
- Use feature branches and pull requests.
- Do not merge a pull request or publish a release without the project owner's explicit approval.
- Never commit secrets, generated credentials, or proprietary game assets.
