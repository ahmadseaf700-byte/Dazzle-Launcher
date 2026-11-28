# DAZZLE LAUNCHER

**One Minecraft Java launcher experience across Android and desktop.**

DAZZLE LAUNCHER is the umbrella project for two platform-specific applications:

- **Dazzle Mobile** — Android launcher, based on the Amethyst-Android codebase.
- **Dazzle Desktop** — desktop launcher for Windows, macOS, and Linux, based on the Prism Launcher codebase.

The platform applications keep their native launch engines and runtime integrations. This repository documents the shared product direction, interface contracts, branding, and cross-platform coordination. It does not replace either platform application.

## Repositories

| Project | Platform | Repository |
|---|---|---|
| Dazzle Launcher | Shared project and specifications | [Dazzle-Launcher](https://github.com/ahmadseaf700-byte/Dazzle-Launcher) |
| Dazzle Mobile | Android | [Dazzle-Mobile](https://github.com/ahmadseaf700-byte/Dazzle-Mobile) |
| Dazzle Desktop | Windows, macOS, Linux | [Dazzle-Desktop](https://github.com/ahmadseaf700-byte/Dazzle-Desktop) |

## Project principles

1. Keep Android and desktop launch engines platform-specific.
2. Share product identity, design language, terminology, and documented data contracts.
3. Do not copy credentials, API secrets, or private authentication tokens between applications.
4. Use official Minecraft account authentication and verify game ownership through the platform's supported authentication flow.
5. Preserve upstream license notices, attribution, and fork disclosures in each application.
6. Treat cross-device sync as a separately designed feature; never assume local settings are automatically synchronized.

## Status

This repository is currently the coordination and specification hub. A shared runtime or backend is **not** implemented yet. Any such component must be designed and reviewed before implementation.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the initial architecture and next milestones.
