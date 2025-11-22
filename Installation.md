# 📥 Installation Guide

AegisGuard is designed for a drop-in installation. Whether you run a single Survival server or a high-performance Folia network, the process is simple.

## 📋 Prerequisites
Before installing, ensure your realm meets these requirements.

| Requirement | Details |
| :--- | :--- |
| **Java Version** | **Java 17** or newer (Required for MC 1.18+). |
| **Server Software** | Spigot, Paper, Purpur, Pufferfish, or **Folia**. |
| **Minecraft Version** | 1.16.5 — 1.20.4+ |

> **⚠️ Note:** Legacy versions (1.8 - 1.12) are **not** supported due to outdated API limitations.

---

## 🚀 Step-by-Step Setup

### 1. Download the Artifact
Get the latest stable release from our official sources.
* [**GitHub Releases**](https://github.com/snazzyatoms/AegisGuard/releases) (Recommended)
* [**SpigotMC Page**](#)

### 2. Install the Plugin
1.  **Stop** your server completely (`stop` command).
2.  Drag the `AegisGuard.jar` file into your server's `/plugins` folder.
3.  **Start** the server.

### 3. Verify Installation
Once the server is live, check your console for the startup message. You should see the Aegis awakening:
> `[AegisGuard] Folia detected. Enabling Folia-compatible schedulers.`
> `[AegisGuard] AegisGuard v1.0.0 enabled.`

Run the command `/ag` in-game. If the GUI opens, you are ready!

---

## 🧩 Optional Dependencies (Highly Recommended)
AegisGuard works standalone, but these plugins unlock its full potential.

| Plugin | Feature Unlocked |
| :--- | :--- |
| **[Vault](https://www.spigotmc.org/resources/vault.34315/)** | Enables **Economy**, **Upkeep**, and **Marketplace**. (Requires an economy plugin like EssentialsX). |
| **[Dynmap](https://www.spigotmc.org/resources/dynmap.274/)** | Adds live **Map Rendering** of all claims (Green for players, Red for Server). |
| **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** | Adds chat placeholders like `%aegis_owner%` and `%aegis_plot_name%`. |
| **[LuckPerms](https://luckperms.net/)** | Essential for managing **Permissions** and User Groups. |

---

## 🔄 Updating
To update AegisGuard to a newer version:
1.  **Stop** the server.
2.  **Delete** the old `.jar` file.
3.  **Upload** the new `.jar` file.
4.  **Restart** the server.

> *Note: Your `config.yml`, `messages.yml`, and database (`plots.yml` or SQL) will be preserved automatically.*

---

<div align="center">

<br/>

### 🛡️ Forged by Aegis Divine 🛡️
*Protecting realms with code and spirit.*

[**Support Discord**](#) &nbsp;•&nbsp; [**Spigot Page**](#) &nbsp;•&nbsp; [**Report an Issue**](#)

<br/>

*"Simple. Steadfast. Eternal."*
<br/>
Made with ❤️ for the Minecraft Community.

</div>