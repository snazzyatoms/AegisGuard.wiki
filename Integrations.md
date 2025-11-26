# 🗺️ Integrations & Compatibility

AegisGuard is designed to play nicely with the modern Minecraft ecosystem. However, like any powerful shield, it cannot be wielded alongside another shield.

## ✅ Supported Plugins (Green Light)
These plugins are natively supported or highly recommended.

| Plugin | Function | Compatibility Notes |
| :--- | :--- | :--- |
| **Vault** | Economy API | **Required** if you want to use Money for claiming. |
| **EssentialsX** | Economy / Chat | Works perfectly via Vault. No conflicts. |
| **CMI** | Economy / Utils | Fully compatible via Vault hook. |
| **TheNewEconomy** | Economy | Fully compatible via Vault hook. |
| **Dynmap** | Web Map | Automatically renders plot borders (Green = Player, Red = Server). |
| **BlueMap** | Web Map | Supported via standard marker API. |
| **PlaceholderAPI** | Chat formatting | Use `%aegis_owner%` or `%aegis_plot%` in chat/tab. |
| **LuckPerms** | Permissions | The recommended permission manager. |
| **WorldGuard** | Global Flags | You can use WG for global regions (like Spawn) alongside AegisGuard. |
| **Multiverse** | World Management | Fully compatible. |
| **DecentHolograms** | Visuals | Compatible. AegisGuard uses packets, so it won't break DH. |

---

## ❌ Incompatible Plugins (Red Light)
**Do NOT install these alongside AegisGuard.**
Running two land-protection plugins simultaneously causes "Event Conflicts" (the plugins fight over who handles the block break).

* ⛔ **GriefPrevention:** Uses a similar "Golden Shovel" mechanic. Will conflict immediately.
* ⛔ **Lands:** Similar chunk-based system. Incompatible.
* ⛔ **Towny / Factions:** These modify chat and land events heavily. Not recommended.
* ⛔ **Residence:** Conflicting selection tool logic.
* ⛔ **RedProtect:** Conflicting region logic.
* ⛔ **PlotSquared:** Do not use on the same world (conflicting generator logic).

> **Rule of Thumb:** If the plugin allows players to claim land via a tool or command, it is **NOT** compatible.

---

## ⚠️ "Use with Caution"
* **Custom Chat Plugins:** If you use a plugin that aggressively formats chat (like *VentureChat* or *ChatControl*), it *might* override the AegisGuard "Channel" feature. You may need to tweak listener priorities in their configs.
* **Heavy Hologram Plugins:** AegisGuard sends packet-based titles/holograms for visuals. While generally compatible, running heavy hologram plugins alongside might cause visual clutter in spawn areas.