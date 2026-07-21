# Player Handbook

Welcome to **AegisGuard** `v1.2.7`.

This handbook explains how to claim land, manage access, grow your territory, use travel and economy features, and protect your community.

> **Server Configuration:** AegisGuard features can be enabled, disabled, or customized by the server owner. If a command, menu option, or feature is unavailable, contact the server staff.

---

## Quick Start Guide

1. Run `/ag wand` to receive your **Aegis Scepter**.
2. **Right-click** the first corner of your desired plot.
3. **Left-click** the opposite diagonal corner.
4. Run `/ag claim` to create the claim.
5. Run `/ag menu` to manage claim settings, roles, and permissions.
6. Run `/ag setspawn` to set your claim home point.

---

## Claiming Land

### Create a Claim

1. Run `/ag wand` to receive the **Aegis Scepter**.
2. **Right-click** the first corner of the area you want to protect.
3. **Left-click** the opposite corner.
4. Run `/ag claim` to confirm the selection.

> The **Aegis Scepter** is used exclusively to select land. It is not intended to be placed as a block.

Depending on server configuration, new players may receive a scepter automatically. The scepter may also be consumed when a claim is successfully created.

---

## Managing Your Claim

Run `/ag menu` while inside your claim to open the AegisGuard management menu.

### Claim Settings

Use **Claim Settings** to control how players and world mechanics interact with your land.

| Setting | Purpose |
| :--- | :--- |
| **PvP** | Allow or prevent player combat inside the claim. |
| **Mob Protection** | Restrict hostile mobs in protected areas. |
| **Fire and Explosions** | Reduce griefing risks from fire, TNT, and creepers. |
| **Containers and Interactions** | Control access to chests, doors, switches, blocks, and other interactions. |
| **Shop Interact** | Allow market or TradeStall interactions where supported. |
| **Safe Zone** | Apply additional visitor-safety rules to the claim. |

> Some advanced settings, including flight-related controls, may require progression, permissions, or staff access.

### Roles and Members

Open **Roles** from the management menu to control access to your claim.

You can:

- Add or remove trusted players.
- Assign roles such as **Member**, **Guest**, or **Helper**.
- Fine-tune which actions each role can perform.
- Restrict unwanted players from entering the claim boundary.

Use roles and claim settings together to create clear access rules for friends, tenants, visitors, and community members.

---

## Subplots and Zones

Subplots allow you to divide a larger claim into smaller managed areas, including rental rooms, market stalls, shared base sections, hotel spaces, and private quarters.

### Create a Subplot

1. Stand inside a claim you manage.
2. Use the **Aegis Scepter** to select two corners within that claim.
3. Run one of the following commands:

```text
/ag subplot <name>
/ag subzone <name>
```

### Zone Manager

Run the following command to open the Zone Manager:

```text
/ag zone
```

The Zone Manager can be used to manage existing subplots and may support:

- Rental rooms and hotel-style spaces.
- Rentable market areas and TradeStalls.
- Guest and tenant access controls.
- Room-specific permissions and interaction settings.
- Shared base sections and community spaces.

Available zone features depend on the server configuration.

---

## Group Claims

Group claims allow multiple players to build together, manage shared land, and contribute to a unified treasury.

| Command | Action |
| :--- | :--- |
| `/ag group create <name>` | Establish a new group identity. |
| `/ag group invite <player>` | Invite a player to your group. |
| `/ag group deposit <amount>` | Contribute funds to the shared treasury. |
| `/ag group claim` | Claim land under the group's ownership. |

Use group claims when a town, guild, building team, or community project needs shared ownership, collaborative resources, and group-level land management.

---

## Territory Progression

### Plot Ascension

Plot Ascension allows your claim to level up and unlock enhanced capabilities over time.

```text
/ag level
```

Use the Plot Ascension menu to review your current tier, active benefits, upgrade requirements, and future rewards.

Possible progression benefits include:

- Additional member-capacity limits.
- Stronger claim perks and defense mechanics.
- Progression-based territory advantages.
- Access to advanced server-configured features.

### Frontier Expansion

Frontier Expansion is AegisGuard's claim-growth system.

Use the **Expansion** menu to review and apply for available growth options:

- Request additional land area.
- Review next-tier plot sizes.
- View costs and expansion requirements.
- Track pending expansion requests.

Expansion limits, requirements, and costs are configured by the server.

---

## Travel and Navigation

AegisGuard includes built-in navigation tools so you can move between your claims and approved destinations easily.

| Command | Action |
| :--- | :--- |
| `/ag setspawn` | Set your claim's default teleport point. |
| `/ag home` | Teleport directly to your claim home. |
| `/ag visit <player or claim>` | Visit public plots or trusted player claims. |

The **Travel Menu** may provide access to:

- Your personal claims.
- Trusted player plots.
- Public server waypoints.
- Rental zones.
- Market destinations.
- Other server-approved locations.

---

## Economy, Markets, and TradeStalls

### Market Commands

| Command | Action |
| :--- | :--- |
| `/ag market` | Open the global market menu. |
| `/ag market local` | Access the local market for the current plot or zone. |

### Selling Land

| Command | Action |
| :--- | :--- |
| `/ag sell <price>` | List your active claim for sale. |
| `/ag unsell` | Remove your claim listing from the market. |

### TradeStalls

TradeStalls provide protected, plot-based shopfronts where players can browse items through a dedicated interface.

Depending on server configuration, TradeStalls may support:

- Server economy currency.
- **ClaimBlocks**.
- Compatible external shop plugins.
- Rental stalls and market zones.

### ClaimBlocks

ClaimBlocks can be used for land expansion, claim upgrades, and economic trading.

| Command | Action |
| :--- | :--- |
| `/ag blocks` | View your current ClaimBlock balance. |
| `/ag blocks buy <amount>` | Purchase additional ClaimBlocks. |
| `/ag blocks sell <amount>` | Sell unused ClaimBlocks. |
| `/ag blocks earnings <on, off, or status>` | Manage passive earning tracking. |
| `/ag ledger` | Review your ClaimBlock transaction history. |

Some servers may also allow ClaimBlocks to be earned through playtime or other configured activities.

---

## Security and Moderation

Use these commands to manage unwanted visitors and secure your territory.

| Command | Action |
| :--- | :--- |
| `/ag kick <player>` | Remove a player from your claim. |
| `/ag ban <player>` | Prevent a player from entering your claim. |
| `/ag unban <player>` | Remove an entry ban from a player. |

> **Best Practice:** Combine moderation commands with **Roles** and **Claim Settings** through `/ag menu` to control entry, combat, and interaction rules over the long term.

---

## In-Game Help and Resources

Need help while playing?

1. Run `/ag menu`.
2. Select the **Guardian's Guide** or **Info Book**.

The guide contains step-by-step information for AegisGuard systems, including:

- Claiming land.
- Managing settings and roles.
- Subplots and zones.
- Group claims.
- Territory progression.
- Travel and navigation.
- Economy and ClaimBlocks.
- Markets and TradeStalls.
- Security and moderation.

---

> *Simple. Steadfast. Eternal.*
