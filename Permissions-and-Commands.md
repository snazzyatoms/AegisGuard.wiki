# Permissions and Commands

This reference lists the main commands and recommended permissions for **AegisGuard** `v1.2.7`.

> **Important Notes**
>
> - **Claim Status** is no longer part of the primary player flow.
> - **Biome Studio** is not part of the active plugin flow.
> - **Frontier Expansion** is AegisGuard's current presentation for land expansion. It remains the plot-expansion system, presented through a more distinct identity and GUI flow.
> - The recommended permission bundles are `aegis.user` for regular players and `aegis.admin` for administrators.

---

## Player Essentials

Basic commands for claiming, travel, and personal plot management.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag wand` | `aegis.user` | Receive the **Aegis Scepter** for normal claim selection. |
| `/ag claim` | `aegis.user` | Claim the selected area as a personal plot. |
| `/ag unclaim` | `aegis.user` | Remove the plot you are standing in. |
| `/ag menu` | `aegis.user` | Open the main AegisGuard menu. |
| `/ag help` | `aegis.user` | View the command and help summary. |
| `/ag cost` | `aegis.user` | Preview a claim cost before confirming. |
| `/ag resize <direction> <amount>` | `aegis.user` | Expand or shrink a plot. Directions are `north`, `south`, `east`, or `west`. |
| `/ag setspawn` | `aegis.user` | Set a plot home point. |
| `/ag home` | `aegis.user` | Teleport to a plot home point. |
| `/ag visit` | `aegis.user` | Open the Travel menu. |
| `/ag stuck` | `aegis.user` | Escape to a safer nearby location. |
| `/ag rename <name>` | `aegis.user` | Set a custom plot name. |
| `/ag setdesc <text>` | `aegis.user` | Set a plot description. |
| `/ag welcome <message>` | `aegis.user` | Set a plot welcome message. Leave the message blank to clear it. |
| `/ag farewell <message>` | `aegis.user` | Set a plot farewell message. Leave the message blank to clear it. |

---

## Notifications

AegisGuard separates claim greetings from administrative updates.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag notify` | `aegis.notify` | Show notification help and current behavior. |
| `/ag notify greetings <on or off>` | `aegis.notify` | Toggle claim enter and exit notifications. |
| `/ag notify admin <on or off>` | `aegis.notify` | Toggle administrative updates for eligible players. |
| `/ag notify all <on or off>` | `aegis.notify` | Toggle greeting and administrative notifications together. |

### Notification Notes

- Servers using per-player notification mode allow players to manage their own preferences.
- Servers that force notifications globally may limit player toggles.
- Staff may also use `aegis.notify.bypass` and `aegis.notify.others`.

---

## Empire Building

Commands that grow, organize, and improve land.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag merge <direction>` | `aegis.user` | Merge a plot with an adjacent plot you own. Directions are `north`, `south`, `east`, or `west`. |
| `/ag zone` | `aegis.user` | Open the Zone Manager for rentals, rooms, and sub-areas. |
| `/ag subplot <name>` | `aegis.user` | Create a subplot from the current wand selection inside your plot. |
| `/ag subzone <name>` | `aegis.user` | Alias for `/ag subplot`. |
| `/ag level` | `aegis.user` | Open **Plot Ascension**. |
| `/ag like` | `aegis.user` | Like the plot you are currently visiting. |

### Frontier Expansion

**Frontier Expansion** is the AegisGuard name for the land-expansion system.

It allows players to:

- Expand a plot.
- Request additional land.
- Grow territory through the available expansion flow.

The system retains the purpose of standard plot expansion while providing a clearer identity and more polished GUI presentation.

---

## Groups and Shared Plots

Commands for shared progression and group-owned land.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag group create <name>` | `aegis.user` | Create a new plot group. |
| `/ag group invite <player>` | `aegis.user` | Invite a nearby player to the group. |
| `/ag group accept <name>` | `aegis.user` | Accept a pending group invitation. |
| `/ag group status` | `aegis.user` | View group treasury and membership details. |
| `/ag group deposit <amount>` | `aegis.user` | Deposit money into the shared group treasury. |
| `/ag group claim` | `aegis.user` | Claim the first group plot from the current wand selection. |
| `/ag group leave` | `aegis.user` | Leave the current group. |
| `/ag group kick <player>` | `aegis.user` | Remove a player from the group when you are the leader. |
| `/ag group disband` | `aegis.user` | Disband the current group when allowed. |

---

## Plot Moderation

Owner-level tools for managing behavior on your land.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag kick <player>` | `aegis.user` | Remove a player from your plot. |
| `/ag ban <player>` | `aegis.user` | Block a player from entering your plot. |
| `/ag unban <player>` | `aegis.user` | Remove a player from your plot ban list. |

---

## Economy and Marketplace

Commands for selling land, browsing markets, ClaimBlocks, and related economy tools.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag sell <price>` | `aegis.user` | List the current plot for sale. |
| `/ag unsell` | `aegis.user` | Remove a plot from sale. |
| `/ag market` | `aegis.user` | Open the main market menu. |
| `/ag market local` | `aegis.user` | Open the Local Market for the current plot or area. |
| `/ag market global` | `aegis.user` | Open the global market view. |
| `/ag auction` | `aegis.user` | Open the auction browser. |

### ClaimBlocks

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/ag ledger` | `aegis.user` | View the land ledger and ClaimBlock summary. |
| `/ag blocks` | `aegis.user` | View ClaimBlock information and help. |
| `/ag blocks buy <amount>` | `aegis.claimblocks.buy` | Buy ClaimBlocks with Vault money. |
| `/ag blocks sell <amount>` | `aegis.claimblocks.sell` | Sell ClaimBlocks when enabled by the server. |
| `/ag blocks earnings <on, off, or status>` | `aegis.user` | Manage passive ClaimBlock earnings when the server allows opt-out. |

### ClaimBlocks Permission Notes

Exchange access is controlled by:

- `aegis.claimblocks.exchange`
- `aegis.claimblocks.buy`
- `aegis.claimblocks.sell`

Playtime earnings are controlled by:

- `aegis.earn.blocks`

Additional staff or server-owner bypass nodes include:

- `aegis.claimblocks.exchange.bypass`
- `aegis.claimblocks.selllock.bypass`
- `aegisguard.claimblocks.selllock.bypass`

---

## Server Administration

High-level commands for administrators, owners, and trusted staff.

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/agadmin menu` | `aegis.admin` | Open the administrator control panel. |
| `/agadmin reload` | `aegis.admin` or `aegis.reload` | Reload configuration and language files. |
| `/agadmin bypass` | `aegis.admin.bypass` | Toggle protection-bypass mode. |
| `/agadmin wand` | `aegis.admin.wand` | Receive the **Sentinel's Scepter** by default. |
| `/agadmin wand server` | `aegis.admin.wand` | Explicitly receive the Sentinel's Scepter for server-zone claiming. |
| `/agadmin claim` | `aegis.serverzone.manage` or `aegis.admin.manage` | Confirm the current selection as a server zone. |
| `/agadmin wand migration` | `aegis.admin.wand` | Receive the migration wand. |
| `/agadmin doctor` | `aegis.admin` | Generate a diagnostics report. |
| `/agadmin snapshot here [reason]` | `aegis.admin` | Create a manual recovery snapshot for the current plot. |
| `/agadmin restore here` | `aegis.admin` | Restore the latest snapshot for the current plot. |

### Server Zone Claiming

Create a server zone with the following process:

1. Run `/agadmin wand server`.
2. Right-click the first corner.
3. Left-click the second corner.
4. Run `/agadmin claim`.

This creates a **server zone**, not a personal player claim.

### Server Plot Management

Server plots and server zones are staff-owned protected areas. Use them for spawn, public hubs, marketplaces, event grounds, staff facilities, infrastructure, and other areas that should not belong to an individual player.

Use the administrator panel to access available server-plot controls:

```text
/agadmin menu
```

The following permissions are recommended for staff who need to create or manage server plots.

| Permission | Purpose |
| :--- | :--- |
| `aegis.admin` | Grants the standard administrator command bundle and access to the admin control panel. |
| `aegis.serverzone.manage` | Allows management of server zones and staff-owned protected areas. |
| `aegis.admin.manage` | Allows management of plots owned by other players when staff intervention is required. |
| `aegis.admin.wand` | Allows use of the Sentinel's Scepter for server-zone and migration selections. |
| `aegis.admin.bypass` | Allows protection-bypass mode when needed for authorized maintenance. |
| `aegis.admin.bypass-limits` | Allows staff to ignore normal plot-size and limit restrictions. |

### Recommended Server-Plot Workflow

1. Open `/agadmin menu` to review available administrative controls.
2. Use `/agadmin wand server` to receive the Sentinel's Scepter.
3. Select the required server area with a right-click first corner and left-click second corner.
4. Run `/agadmin claim` to create the server zone.
5. Use the administrator panel and `aegis.serverzone.manage` permission to maintain server-owned areas.
6. Use `/agadmin bypass` only for authorized maintenance inside protected land.

> **Staff Guidance:** Grant `aegis.serverzone.manage` only to trusted staff. Server zones protect shared server infrastructure and should be managed separately from regular player claims.

---

## Migration Tools

> **Required Permission:** `aegis.admin.migrate`

| Command | Recommended Permission | Description |
| :--- | :--- | :--- |
| `/agadmin migrate` | `aegis.admin.migrate` | Open the migration wizard or GUI. |
| `/agadmin migrate help` | `aegis.admin.migrate` | Show migration help. |
| `/agadmin migrate list` | `aegis.admin.migrate` | List supported detected migration sources. |
| `/agadmin migrate preview <source>` | `aegis.admin.migrate` | Preview what would be imported. |
| `/agadmin migrate import <source>` | `aegis.admin.migrate` | Start an import for a supported source. |
| `/agadmin migrate import <source> --force` | `aegis.admin.migrate` | Import with overlap-forcing behavior. |
| `/agadmin migrate import <source> --world=<name>` | `aegis.admin.migrate` | Import one world only. |
| `/agadmin migrate import <source> --no-trusted` | `aegis.admin.migrate` | Skip trusted members during import. |
| `/agadmin migrate import <source> --no-flags` | `aegis.admin.migrate` | Skip flags during import. |

### Migration Examples

```text
/agadmin migrate list
/agadmin migrate preview griefprevention
/agadmin migrate import griefprevention
/agadmin migrate import gd --force
/agadmin migrate import lands --world=survival
```

### Migration Notes

- Preview migrations before importing on larger servers.
- Use world filters for gradual migrations.
- Use `--force` carefully because it permits overlap-forcing behavior.
- Supported import sources include:
  - `griefprevention` or `gp`
  - `griefdefender` or `gd`
  - `lands`

---

## Staff Bypass and Utility Permissions

Useful optional nodes for trusted staff and elevated server roles.

| Permission | Description |
| :--- | :--- |
| `aegis.notify.bypass` | Receive plot notifications when normal toggles are restricted. |
| `aegis.notify.others` | Manage notification preferences for other players. |
| `aegis.claimblocks.exchange.bypass` | Bypass ClaimBlocks exchange cooldowns and limits. |
| `aegis.claimblocks.selllock.bypass` | Bypass ClaimBlocks sell-lock restrictions. |
| `aegisguard.claimblocks.selllock.bypass` | Legacy compatibility bypass node for older setups. |
| `aegis.admin.bypass-limits` | Ignore normal plot-size and limit restrictions. |
| `aegis.admin.manage` | Manage plots owned by other players. |
| `aegis.serverzone.manage` | Manage server zones and other staff-owned protected areas. |
| `aegis.market.manage` | Manage public market or utility plots. |
| `aegis.staff.co_owner` | Grant co-owner-style staff access for elevated server roles. |
| `aegis.staff.market_steward` | Grant market-steward-style staff access for managed market areas. |

---

## Recommended LuckPerms Setup

### Regular Players

Grant the standard player bundle:

```text
/lp group default permission set aegis.user true
```

If the server uses ClaimBlocks exchange and passive earnings, also consider:

```text
/lp group default permission set aegis.claimblocks.exchange true
/lp group default permission set aegis.claimblocks.buy true
/lp group default permission set aegis.claimblocks.sell true
/lp group default permission set aegis.earn.blocks true
```

### Administrators and Owners

Grant the standard administrator bundle:

```text
/lp group admin permission set aegis.admin true
```

For a full owner or development-test setup:

```text
/lp user <name> permission set aegis.* true
```

### Recommended Permission Bundles

- `aegis.user`
- `aegis.admin`

### Important Special Nodes

- `aegis.claimblocks.exchange`
- `aegis.claimblocks.buy`
- `aegis.claimblocks.sell`
- `aegis.earn.blocks`
- `aegis.admin.migrate`
- `aegis.serverzone.manage`
- `aegis.admin.wand`

---

> *Simple. Steadfast. Eternal.*
