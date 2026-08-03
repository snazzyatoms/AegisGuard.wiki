# Installation

AegisGuard is designed for a straightforward installation on single servers and larger Paper or Folia networks.

**AegisGuard 1.3.0** installs the same way as previous releases. Existing 1.2.7 claims, configs, and plot data remain valid and are migrated automatically on first startup.

## Requirements

Confirm that the server meets these requirements before installing.

| Requirement | Supported Version / Software |
| :--- | :--- |
| Java | **Java 21** or newer (required for AegisGuard 1.3.0) |
| Server Software | Paper, Purpur, Pufferfish, or Folia (Spigot-compatible forks supported) |
| Minecraft | `1.20`+ through current supported releases |

> **Note:** Minecraft versions `1.8` through `1.12` are not supported because of legacy API limitations. Servers still on Java 17 must upgrade the JVM before running 1.3.0.

---

## Install AegisGuard

### 1. Download

Download the latest stable AegisGuard **1.3.0** release from an official source:

- [GitHub Releases](https://github.com/snazzyatoms/AegisGuard/releases) - Recommended
- [SpigotMC](#)

Use the main plugin jar from the release assets (for example `AegisGuard-1.3.0.jar`). Do not install API-only jars as the server plugin.

### 2. Add the Plugin

1. Stop the server completely with the `stop` command.
2. Place the AegisGuard jar in the server's `plugins` folder.
3. Start the server.

On first launch, AegisGuard creates its data folder and writes default configuration files. Configuration schema upgrades are applied automatically when needed.

### 3. Confirm It Loaded

After the server starts, check the console for the AegisGuard enable message. Folia servers should also report that Folia-compatible scheduling has been enabled.

Run `/ag` or `/ag menu` in game. If AegisGuard responds or opens the Guardian Codex, the installation is complete.

---

## Optional Dependencies

AegisGuard works without dependencies. Install the following plugins to enable additional features.

| Plugin | Enables |
| :--- | :--- |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy features, upkeep, marketplace support, and optional route rewards. Requires a compatible economy provider. |
| [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) | Live claim rendering on the server map. |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | AegisGuard placeholders for chat, scoreboards, and other integrations. |
| [LuckPerms](https://luckperms.net/) | Permission and group management. |

---

## Updating from 1.2.7 to 1.3.0

Use this process when updating AegisGuard:

1. Back up the full server, or at least `plugins/AegisGuard/`.
2. Confirm the host is running **Java 21+**.
3. Stop the server completely.
4. Remove the previous AegisGuard jar from the `plugins` folder.
5. Add the new AegisGuard 1.3.0 jar.
6. Start the server.

> **Your data is preserved.** Updating does not remove `config.yml`, language files, or existing plot data stored in `plots.yml` or a configured SQL database. 1.3.0 may add new files such as alliance or route data and will bump `config_schema` safely with a backup when migration runs.

After updating, verify:

- `/ag menu` opens normally
- Existing claims still protect correctly
- Optional new features appear with safe defaults (Guest Passes, Lockdown, Realm Profile, Routes, Alliance Access)

---

## Fresh Install Checklist

- [ ] Java 21+ is installed on the host
- [ ] AegisGuard 1.3.0 jar is in `plugins/`
- [ ] Server starts without AegisGuard errors
- [ ] `/ag wand` and `/ag claim` work for a test player
- [ ] `/ag menu` opens the Guardian Codex
- [ ] Vault/economy is installed if you want paid claims, markets, or rewards

---

## Support

- [GitHub Releases](https://github.com/snazzyatoms/AegisGuard/releases)
- [SpigotMC](#)
- [Support Discord](#)
- [Report an Issue](#)

> *Simple. Steadfast. Eternal.*