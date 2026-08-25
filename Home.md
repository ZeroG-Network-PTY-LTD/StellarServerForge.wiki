# StellarServerForge Wiki

StellarServerForge is a Java/Swing desktop app for setting up, launching, and maintaining modded
Minecraft servers (Forge, NeoForge, Fabric, Quilt, Vanilla). It replaces
[`Universalator`](../../batfile/UNIVERSALATOR_SPEC.md), a legacy Windows batch-script tool, with a
proper cross-platform GUI built by [ZeroG Network](https://github.com/ZeroG-Network-PTY-LTD).

This wiki is versioned in-repo at `docs/wiki/` so it stays in sync with the code it documents.

## Pages

- **[Getting Started](Getting-Started)** — installing, first run, the setup wizard.
- **[Architecture](Architecture)** — package layout, the CardLayout screen model, data flow.
- **[Java Provisioning](Java-Provisioning)** — how the app finds or downloads a matching JDK.
- **[Mod Loaders](Mod-Loaders)** — Forge/NeoForge/Fabric/Quilt version resolution and installs.
- **[ZeroG Mods Catalog](ZeroG-Mods-Catalog)** — the zero-setup Modrinth/CurseForge mod install screen.
- **[Networking](Networking)** — port conflicts, UPnP, firewall checks.
- **[Mod Scanning](Mod-Scanning)** — client-only mod detection and MCreator scanning.
- **[Utilities](Utilities)** — icon generation, server-pack export, run scripts, purge.
- **[Settings Reference](Settings-Reference)** — every field in `settings.json`.
- **[Security](Security)** — secret storage, path sanitization, rate limiting.
- **[Building and CI](Building-and-CI)** — Gradle tasks, packaging, the release/Discord pipeline.

## Quick links

- Repo: https://github.com/ZeroG-Network-PTY-LTD/StellarServerForge
- Legacy tool spec (what this app replaces): [`batfile/UNIVERSALATOR_SPEC.md`](https://github.com/ZeroG-Network-PTY-LTD/StellarServerForge/blob/main/batfile/UNIVERSALATOR_SPEC.md)
- CurseForge proxy: [`proxy-php/README.md`](https://github.com/ZeroG-Network-PTY-LTD/StellarServerForge/blob/main/proxy-php/README.md)
