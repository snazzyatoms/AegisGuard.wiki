# Installation

AegisGuard is designed for a straightforward installation on single servers and larger Paper or Folia networks.

## Requirements

Confirm that the server meets these requirements before installing.

| Requirement | Supported Version / Software |
| :--- | :--- |
| Java | Java 17 or newer |
| Server Software | Spigot, Paper, Purpur, Pufferfish, or Folia |
| Minecraft | `1.16.5` through current supported releases |

> **Note:** Minecraft versions `1.8` through `1.12` are not supported because of legacy API limitations.

---

## Install AegisGuard

### 1. Download

Download the latest stable AegisGuard release from an official source:

- [GitHub Releases](https://github.com/snazzyatoms/AegisGuard/releases) - Recommended
- [SpigotMC](#)

### 2. Add the Plugin

1. Stop the server completely with the `stop` command.
2. Place `AegisGuard.jar` in the server's `plugins` folder.
3. Start the server.

### 3. Confirm It Loaded

After the server starts, check the console for the AegisGuard enable message. Folia servers should also report that Folia-compatible scheduling has been enabled.

Run `/ag` in game. If AegisGuard responds or opens the Guardian Codex, the installation is complete.

---

## Optional Dependencies

AegisGuard works without dependencies. Install the following plugins to enable additional features.

| Plugin | Enables |
| :--- | :--- |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy features, upkeep, and marketplace support. Requires a compatible economy provider. |
| [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) | Live claim rendering on the server map. |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | AegisGuard placeholders for chat, scoreboards, and other integrations. |
| [LuckPerms](https://luckperms.net/) | Permission and group management. |

---

## Updating

Use this process when updating AegisGuard:

1. Stop the server completely.
2. Remove the previous `AegisGuard.jar` from the `plugins` folder.
3. Add the new `AegisGuard.jar`.
4. Start the server.

> **Your data is preserved.** Updating does not remove `config.yml`, `messages.yml`, or existing plot data stored in `plots.yml` or a configured SQL database. Back up the server before every update.

---

## Support

- [GitHub Releases](https://github.com/snazzyatoms/AegisGuard/releases)
- [SpigotMC](#)
- [Support Discord](#)
- [Report an Issue](#)

> *Simple. Steadfast. Eternal.*