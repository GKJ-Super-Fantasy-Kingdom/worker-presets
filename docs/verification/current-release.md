# Current release

- Status — Local package verified.
- Package — WorkerPresets 0.1.6
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — WorkerPresets-0.1.6.zip
- ZIP SHA-256 — 54fccffee2518cfd01b8ec6e2aa6fc511422ed383ba710877a0757479acde7ca
- DLL SHA-256 — b31c595428b825e0688dbdd8d04a7cf142caa5b98fc9bfe538e241a56840c438
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../WorkerPresets.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 8ce713fee36d44568e8bb6432c43edcadd5e323d. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
