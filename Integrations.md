# Integrations and Compatibility

AegisGuard `v1.2.7` is designed to work alongside the modern Minecraft plugin ecosystem. It provides land protection while allowing compatible economy, permissions, mapping, shop, database, and community tools to operate around it.

> **Important:** Do not run AegisGuard alongside another player land-protection plugin in the same world. Two protection systems can compete for the same interaction events, resulting in inconsistent protection behavior, blocked actions, or bypasses.

---

## Supported and Recommended Plugins

The following plugins are supported integrations or commonly recommended companions for an AegisGuard server.

| Plugin | Function | Compatibility Notes |
| :--- | :--- | :--- |
| Vault | Economy API | Recommended for servers that use currency-based claims, markets, upkeep, or ClaimBlock exchange features. |
| EssentialsX | Economy and Chat | Compatible as an economy provider and general server utility suite. |
| ChestShop | Player Shops | Compatible. Players can create shops within claims when their role and claim settings allow it. |
| QuickShop | Player Shops | Compatible. Claim protection controls chest access while authorized members can create and manage shops. |
| ShopGUI+ | Server Shop | Compatible with menu-based server economies. |
| Dynmap | Web Map | Can display player and server-plot borders when map rendering is enabled. |
| BlueMap | Web Map | Compatible through standard marker support for 3D map visualization. |
| Pl3xMap | Web Map | Compatible with fast 2D map rendering. |
| PlaceholderAPI | Placeholders | Use AegisGuard placeholders such as `%aegis_owner%`, `%aegis_plot%`, and `%aegis_role%` where configured. |
| LuckPerms | Permissions | Recommended permission manager for player, staff, and integration permission nodes. |
| WorldGuard | Global Regions | Can be used for global regions, such as spawn, alongside AegisGuard player claims. Avoid overlapping protection rules unless intentionally configured. |
| Multiverse | World Management | Compatible with multi-world server setups. |
| DecentHolograms | Visuals | Generally compatible with AegisGuard visual systems. |

> **Map Rendering:** Border colors, marker behavior, and display options depend on the enabled map integration and server configuration. Player and server plots can use different visual styling where supported.

---

## Native Integrations

AegisGuard includes selected integrations directly in the core plugin. These features do not require a separate bridge plugin when they are enabled and configured.

### Discord Integration

Connect important server events to Discord through webhooks.

Supported event logging may include:

- Land claims.
- Claim deletions.
- Plot merges.
- Administrative actions.

Configure Discord integration by placing the webhook URL in `config.yml` and enabling the relevant event options.

> Keep webhook URLs private. Anyone with the URL may be able to post messages to that Discord channel.

### Database Support

AegisGuard supports local and networked database storage options.

| Database | Recommended Use |
| :--- | :--- |
| MySQL or MariaDB | Recommended for production servers, larger communities, and multi-server environments. |
| SQLite | Default local file storage. Suitable for smaller servers and requires no separate database setup. |

Back up your database or local data files before major updates, configuration changes, or migrations.

---

## Incompatible Land-Protection Plugins

Do **not** run these plugins as parallel player claim systems in the same world as AegisGuard.

| Plugin | Why It Conflicts |
| :--- | :--- |
| GriefPrevention | Provides overlapping claim selection and land-protection behavior. |
| Lands | Provides a competing land-claim and territory-management system. |
| Towny or Factions | Provides overlapping territory, membership, and land-event handling. |
| Residence | Uses conflicting region and selection behavior. |
| RedProtect | Provides conflicting region-protection logic. |
| PlotSquared | Do not use as a parallel claim system in the same world because plot-world and protection behavior can conflict. |

> **Rule of Thumb:** If another plugin lets players independently claim and protect land through tools, commands, chunks, or regions, do not use it as a second player-protection system alongside AegisGuard in the same world.

### Migration Guidance

If moving from a supported protection plugin, use AegisGuard's migration tools instead of running both systems permanently. Review every migration in preview mode and create a full server backup before importing live claim data.

---

## Use with Caution

The following plugins and systems can be used with AegisGuard, but require appropriate configuration and staff oversight.

### WorldEdit and FastAsyncWorldEdit

AegisGuard can restrict WorldEdit operations inside claims to protect player builds.

- **Administrators:** Use `/agadmin bypass` only when authorized maintenance is required inside protected land.
- **Players:** Do not grant broad WorldEdit bypass permissions by default. Allow access only when the server's rules and claim-permission model support it.

Review both AegisGuard and WorldEdit or FAWE permissions before allowing large-scale editing tools on a live server.

### Custom Chat Plugins

Plugins that aggressively format, replace, or reroute chat messages can override AegisGuard channel or placeholder behavior.

Examples include VentureChat and ChatControl. If chat features do not behave as expected, review plugin listener priorities, PlaceholderAPI configuration, and formatting rules in the chat plugin.

### Heavy Hologram and Visual Plugins

AegisGuard visual effects are generally compatible with hologram plugins. However, many simultaneous holograms, titles, markers, or spawn-area visuals can create clutter and reduce client performance.

Keep spawn, market, and event areas visually focused. Test visual combinations with typical player counts before deploying them broadly.

---

## Compatibility Checklist

Before launching AegisGuard on a live server:

1. Use only one player land-protection system per world.
2. Install Vault and a compatible economy provider if currency features are enabled.
3. Configure LuckPerms permission bundles for players and staff.
4. Test shop plugins, map markers, and WorldEdit behavior inside a protected test claim.
5. Configure database storage appropriate for the server size.
6. Back up data before migrations, major updates, or integration changes.
7. Review console output after startup for missing optional dependencies or configuration warnings.

---

> *Simple. Steadfast. Eternal.*
