# Frequently Asked Questions

This FAQ covers common questions about **AegisGuard** `v1.2.7`.

> **Server Configuration:** AegisGuard is highly configurable. Commands, costs, economy routes, integrations, and optional systems may differ between servers.

---

## Is AegisGuard compatible with Folia?

**Yes.** AegisGuard `v1.2.7` declares Folia support and detects Folia at startup.

On Folia, AegisGuard uses compatible global-region, entity-region, and asynchronous scheduling paths where appropriate. On standard servers, it uses the normal Bukkit scheduler path.

AegisGuard is designed for modern Paper-compatible servers and also includes a standard Bukkit or Spigot execution path. Always test a new plugin version on a staging server before deploying it to a large live network.

---

## Which Minecraft and Java versions are supported?

AegisGuard `v1.2.7` targets the modern Minecraft server ecosystem.

| Requirement | Supported Target |
| :--- | :--- |
| Minecraft Server API | `1.20+` |
| Java | Java `17` or newer |
| Server Software | Paper and Folia are recommended; a standard Bukkit or Spigot path is also included. |

Legacy Minecraft versions, including `1.8` through `1.12`, are not supported.

---

## Can I disable economy features?

**Yes.** Economy behavior is controlled by the server configuration.

AegisGuard can route supported costs through Vault, ClaimBlocks, or configured fallbacks. If Vault is unavailable or disabled, AegisGuard can fall back to ClaimBlocks for systems that support that route.

To run a free-claim server, configure claim and related costs appropriately and disable recurring upkeep if it is not wanted.

> Disabling Vault alone does not automatically make every AegisGuard action free. Review the configured currency routes, ClaimBlock settings, claim costs, and upkeep settings together.

---

## Can players pay with items, experience, or levels instead of money?

AegisGuard `v1.2.7` includes currency types for Vault money, ClaimBlocks, experience, levels, and items. The default configuration routes primary player economy features through Vault and can fall back to ClaimBlocks where supported.

The configuration also includes item-cost settings, such as a material and amount. Before enabling an item, experience, or level-based payment flow on a live server, test the configured feature on a staging server to confirm that it is wired into the intended action.

For the standard supported economy flow, use Vault with a compatible economy provider or ClaimBlocks.

---

## How do I create a spawn or server zone?

Use the server-zone workflow:

1. Run `/agadmin wand server` to receive the **Sentinel's Scepter**.
2. Right-click the first corner of the desired area.
3. Left-click the opposite corner.
4. Run `/agadmin claim` to create the server zone.

This creates a staff-owned **server zone**, not a personal player claim.

Recommended permissions:

- `aegis.admin`
- `aegis.admin.wand`
- `aegis.serverzone.manage`

Use `/agadmin menu` to access available administrative controls for server-owned areas.

> The older conversion flow should not be used as the primary `v1.2.7` setup method. Use the Sentinel's Scepter server-zone workflow instead.

---

## Can players rent out parts of their land?

**Yes, when zoning and rentals are enabled by the server.**

Players can create a subplot inside a claim:

1. Stand inside a claim you manage.
2. Use the Aegis Scepter to select two corners within that claim.
3. Run one of the following commands:

```text
/ag subplot <name>
/ag subzone <name>
```

The subplot appears in the **Zone Manager**, where server-supported rental, room, market, and access controls can be configured.

```text
/ag zone
```

This system is suitable for apartments, hotels, market stalls, storage rooms, and other managed spaces.

---

## My Dynmap markers are not showing. What should I check?

Check the following:

1. Confirm Dynmap is installed and enabled.
2. Confirm the AegisGuard setting `hooks.dynmap.enabled` is set to `true` in `config.yml`.
3. Restart the server after changing hook settings. Avoid using `/reload` for plugin-hook troubleshooting.
4. Check the server console for Dynmap hook or configuration messages.
5. If map tiles themselves are missing or black, run the appropriate Dynmap render command for your server, such as `/dynmap fullrender`.

Marker styling and sync behavior are configured under `hooks.dynmap`, including the layer name, sync interval, and plot-border colors.

---

## How do I enable Wilderness Revert?

Wilderness Revert is disabled by default and is intended for SQL-backed storage.

To enable it:

1. Configure AegisGuard to use an SQL storage backend.
2. Set `wilderness_revert.enabled` to `true` in `config.yml`.
3. Configure values such as `revert_after_hours`, `interval_seconds`, and `revert_batch_size` for your server.
4. Restart the server and check the console for the Wilderness Revert startup message.

> **Important:** AegisGuard `v1.2.7` skips Wilderness Revert startup when the active storage backend is not SQL. Test the feature carefully on a backup or staging server before enabling it in production.

---

## Can I customize the Aegis Scepter?

**Yes.** Server owners can customize the standard claim wand through `config.yml`, including its material, name, lore, and claim-consumption behavior.

The administrative Sentinel's Scepter is configured separately under the `admin.wand` section.

AegisGuard identifies its selection tools with Persistent Data Container tags. This prevents ordinary renamed or crafted items from being treated as valid AegisGuard wands.

---

## Does AegisGuard affect player saves or player inventories?

AegisGuard primarily manages land, permissions, selections, economy integrations, and plugin data. It does not alter player save files.

Inventory changes may occur only when a configured system intentionally gives, consumes, or exchanges items, such as claim-wand behavior or configured economy features.

Back up the server before major updates, migrations, or significant configuration changes.

---

## What should I do if a command or menu is unavailable?

Check the following before reporting an issue:

1. Confirm that the feature is enabled in the server configuration.
2. Confirm that the player has the required permission.
3. Confirm that optional dependencies, such as Vault or Dynmap, are installed and enabled when required.
4. Restart the server after changing hook or integration settings.
5. Review the server console and `latest.log` for AegisGuard warnings or errors.

If the issue remains, provide the server version, AegisGuard version, relevant configuration section, permissions, and the applicable console error when contacting support.

---

> *Simple. Steadfast. Eternal.*
