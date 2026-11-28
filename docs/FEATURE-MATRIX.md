# Cross-platform Feature Matrix

| Feature | Dazzle Mobile (Android) | Dazzle Desktop |
|---|---|---|
| Minecraft Java launch | Amethyst base; verify supported devices | Prism base; verify each OS |
| Vanilla versions | Validate version metadata and install flow | Validate version metadata and install flow |
| Fabric / Forge | Upstream support; test compatibility | Prism ecosystem support; test compatibility |
| NeoForge | Validate mobile compatibility | Validate current integration |
| Mod management | Android storage and paths | Desktop filesystem |
| Java runtimes | Android architecture-specific runtimes | OS/architecture-specific runtimes |
| Official Minecraft sign-in | Verify OAuth, profile, and entitlement | Verify OAuth, profile, and entitlement |
| Touch/controller controls | Android-specific | Desktop-specific |
| Cross-device sync | Not implemented | Not implemented |

A check in this matrix is not a claim that Dazzle's branded release has passed QA. Each feature needs clean-install testing, useful error states, privacy review, and platform-specific acceptance tests.

The launchers share product identity and documented contracts only. They do not share executable game runtimes, native libraries, or platform-specific launch code.
