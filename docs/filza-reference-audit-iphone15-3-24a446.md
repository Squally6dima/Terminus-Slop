# FilzaJailed27 reference audit — iPhone 14 Pro Max / iOS 27.0.1

**Author:** @LoberiOS  
**Date:** 2026-12-26  
**Status:** audit only; the target is not enabled for RemoteCall.

## Target under review

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max |
| Machine identifier | `iPhone15,3` |
| SoC family | A16 |
| Architecture | arm64e |
| OS | iOS 27.0.1 |
| Build | `24A446` |

## What Terminus-Slop currently verifies

The repository README lists exact device/build pairs, not blanket support by iOS version. It records `iPhone19,2 / 24A446` and `iPhone12,8 / 24A446`-family support, but does **not** list `iPhone15,3 / 24A446`.

The RemoteCall demo's target dispatcher (`demo/app/demo_target.m`) also uses an exact machine/build allowlist. `iPhone15,3 / 24A446` is not present and therefore remains `RCDemoTargetUnsupported`.

A matching iOS build does not prove that a different SoC/device has the same kernel layout, calling convention, runtime behavior, or hardware path. Do not copy another device's profile or treat this target as supported.

## What FilzaJailed27 contains

The reference repository combines several distinct layers:

- Filza injection and UI integration.
- File/sandbox access helpers.
- APFS ownership/mode operations.
- Kernel exploit and patch-finding components.
- A bundled Terminus backend and a bridge that exposes sandbox-token handling.

Its README claims broad iOS 27 device coverage. That is useful as a project-level claim, but it does not replace an exact, independently validated `iPhone15,3 / 24A446` record in this repository.

The reference project is GPL-3.0 and includes third-party components with their own notices. Any future source-level reuse needs license and attribution review.

## Safe additions suitable for this project

The following can be developed independently of privileged kernel access:

1. **Target diagnostics:** show the device identifier, OS version/build, architecture and a clear verified / unverified state.
2. **Sandboxed file browser:** browse only the app's own container and user-selected document locations.
3. **Import/export:** use the iOS document picker and security-scoped URLs rather than modifying protected system paths.
4. **Read-only inspection:** file metadata, text/plist/JSON previews, hex view for user-selected files, and SHA-256 checksums.
5. **Diagnostics export:** collect app logs and target information into a user-exportable report.
6. **Fail-closed UI:** unknown device/build combinations must stay visibly unsupported and must not auto-run privileged operations.

These are product/UI features, not a way to obtain broader system access.

## Explicit non-goals of this audit

This change does not add or adapt kernel exploit logic, kernel offsets, memory read/write primitives, sandbox escape, APFS ownership patches, SpringBoard RemoteCall, or a new privileged execution path. It does not claim that `iPhone15,3 / 24A446` is supported.

## Next safe milestone

Implement the target-diagnostics screen and a sandbox-only file workflow as separate components. Keep the existing exact-target allowlist fail-closed. Hardware support claims must remain limited to device/build pairs that have actually been validated.
