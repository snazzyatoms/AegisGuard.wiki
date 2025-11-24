# 🔐 Permissions & Commands

This page lists every command available in **AegisGuard v1.0.2+**.

---

## 🏠 Player Essentials
*Basic commands for managing your claim.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag wand` | `aegis.wand` | Receive the Aegis Scepter (Claim Tool). |
| `/ag claim` | `aegis.claim` | Claim the selected area. |
| `/ag unclaim` | `aegis.unclaim` | Delete the claim you are standing in. |
| `/ag menu` | `aegis.menu` | Open the main GUI (Codex, Flags, Roles). |
| `/ag resize <dir> <amt>` | `aegis.resize` | Expand/Shrink claim (e.g. `/ag resize north 5`). |
| `/ag setspawn` | `aegis.setspawn` | Set the teleport landing point. |
| `/ag home` | `aegis.home` | Teleport to your plot's spawn. |
| `/ag visit` | `aegis.visit` | **[NEW]** Open the Travel System GUI to warp to friends. |
| `/ag welcome <msg>` | `aegis.welcome` | Set entry message (Leave empty to clear). |
| `/ag farewell <msg>` | `aegis.farewell` | Set exit message (Leave empty to clear). |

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

## ⚖️ Admin & Utility
*High-level control for Operators.*

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag consume` | `aegis.consume` | Manually destroy the Scepter in your hand. |
| `/ag setwarp <name>` | `aegis.setwarp` | **[NEW]** Set the current plot as a public Server Warp. |
| `/ag delwarp <name>` | `aegis.delwarp` | **[NEW]** Remove a Server Warp status from a plot. |
| `/agadmin menu` | `aegis.admin` | Open the Staff Control Panel. |
| `/agadmin reload` | `aegis.admin` | Reload `config.yml` and `messages.yml`. |
| `/agadmin bypass` | `aegis.bypass` | Toggle Admin Mode (Break/Build in any claim). |

---

## ✅ Recommended LuckPerms Setup

### Group: `default` (Players)
Give these permissions to your players so they can claim, resize, manage plots, and use the travel system.

```yaml
- aegis.use
- aegis.wand
- aegis.claim
- aegis.unclaim
- aegis.menu
- aegis.resize
- aegis.home
- aegis.setspawn
- aegis.visit      # Travel System
- aegis.welcome
- aegis.farewell
- aegis.kick       # Moderation
- aegis.ban
- aegis.unban
- aegis.market     # Economy
- aegis.sell
- aegis.unsell
- aegis.auction