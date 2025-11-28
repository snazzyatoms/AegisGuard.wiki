# 🔐 Permissions & Commands

This page lists every command available in **AegisGuard v1.1.1+**.

---

## 🏠 Player Essentials
*Basic commands for claiming and managing land.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag wand` | `aegis.wand` | Receive the Aegis Scepter (Claim Tool). |
| `/ag claim` | `aegis.claim` | Claim the selected area. |
| `/ag unclaim` | `aegis.unclaim` | Delete the claim you are standing in. |
| `/ag menu` | `aegis.menu` | Open the main GUI (Codex, Flags, Roles). |
| `/ag resize <dir> <amt>` | `aegis.resize` | Expand/Shrink claim (e.g. `/ag resize north 5`). |
| `/ag setspawn` | `aegis.setspawn` | Set the teleport landing point. |
| `/ag home` | `aegis.home` | Teleport to your plot's spawn. |
| `/ag visit` | `aegis.visit` | Open the Travel System GUI to warp to friends. |
| `/ag rename <name>` | `aegis.rename` | **[NEW]** Set a custom display name for your plot. |
| `/ag setdesc <txt>` | `aegis.setdesc` | **[NEW]** Set the description shown in the Travel Menu. |
| `/ag welcome <msg>` | `aegis.welcome` | Set entry message (Leave empty to clear). |
| `/ag farewell <msg>` | `aegis.farewell` | Set exit message (Leave empty to clear). |

---

## 🏙️ Empire Building
*Tools for growing your land and community.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag zone` | `aegis.zone` | Open the Sub-Claim Manager (Rentable Areas). |
| `/ag level` | `aegis.level` | Open the Plot Upgrade Menu to unlock buffs. |
| `/ag like` | `aegis.like` | Give a "Like" (Reputation) to the plot you are standing in. |
| *(GUI Only)* | `aegis.biome` | Ability to use the Biome Changer in the Flags Menu. |

---

## 🛡️ Plot Moderation
*Tools for owners to police their own land.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag kick <player>` | `aegis.kick` | Teleport a player out of your plot to Spawn. |
| `/ag ban <player>` | `aegis.ban` | Permanently block a player from entering. |
| `/ag unban <player>` | `aegis.unban` | Allow a banned player to enter again. |

---

## 💰 Economy & Marketplace
*Buy, sell, and trade land.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag sell <price>` | `aegis.sell` | List your current plot on the Marketplace. |
| `/ag unsell` | `aegis.unsell` | Remove your plot from the Marketplace. |
| `/ag market` | `aegis.market` | Open the Global Marketplace GUI. |
| `/ag auction` | `aegis.auction` | Open the Auction House for expired plots. |

---

## 👑 Server Administration
*High-level control for Operators and Senior Staff.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/agadmin wand` | `aegis.admin.wand` | Get the **Sentinel's Scepter** (Creates Server Zones). |
| `/agadmin convert` | `aegis.convert` | Seize the current plot and convert to Server Zone. |
| `/ag setwarp <name>` | `aegis.setwarp` | Set the current plot as a public Server Warp. |
| `/ag delwarp <name>` | `aegis.delwarp` | Remove a Server Warp status from a plot. |
| `/ag consume` | `aegis.consume` | Manually destroy the Scepter in your hand. |
| `/agadmin menu` | `aegis.admin` | Open the Staff Control Panel. |
| `/agadmin reload` | `aegis.admin` | Reload `config.yml` and `messages.yml`. |
| `/agadmin bypass` | `aegis.bypass` | Toggle Admin Mode (Break/Build in any claim). |
| *(Passive)* | `aegis.admin.manage` | **[DANGER]** Allows editing Flags/Roles of ANY plot (including Server Zones). |

---

## ✅ Recommended LuckPerms Setup

### Group: `default` (Players)
Give these permissions to your players so they can claim, level up, and manage their empires.

```yaml
- aegis.use
- aegis.wand
- aegis.claim
- aegis.unclaim
- aegis.menu
- aegis.resize
- aegis.home
- aegis.setspawn
- aegis.visit      # Travel
- aegis.rename     # Plot Identity
- aegis.setdesc    # Plot Description
- aegis.zone       # Sub-Claims
- aegis.level      # Leveling
- aegis.biome      # Biome Changing
- aegis.like       # Social
- aegis.welcome
- aegis.farewell
- aegis.kick
- aegis.ban
- aegis.unban
- aegis.market
- aegis.sell
- aegis.unsell
- aegis.auction