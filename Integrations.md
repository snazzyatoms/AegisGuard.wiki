# 🗺️ Integrations & Compatibility

AegisGuard is designed to play nicely with the modern Minecraft ecosystem. However, like any powerful shield, it cannot be wielded alongside another shield.

## ✅ Supported Plugins (Green Light)
These plugins are natively supported or highly recommended.

| Plugin | Function | Compatibility Notes |
| :--- | :--- | :--- |
| **Vault** | Economy API | **Optional** in v1.1+. (AegisGuard now supports physical Item & XP economy without Vault). |
| **EssentialsX** | Economy / Chat | Works perfectly. No conflicts. |
| **ChestShop** | Player Shops | **Supported.** Players can create shops inside their claims. |
| **QuickShop** | Player Shops | **Supported.** Chest interactions are protected but shop creation is allowed for members. |
| **ShopGUI+** | Server Shop | Fully compatible for menu-based economies. |
| **Dynmap** | Web Map | Automatically renders plot borders (Green = Player, Red = Server). |
| **BlueMap** | Web Map | Supported via standard marker API. |
| **PlaceholderAPI** | Chat formatting | Use `%aegis_owner%`, `%aegis_plot%`, or `%aegis_role%` in chat/tab. |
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

* **WorldEdit / FAWE:** AegisGuard prevents WorldEdit operations inside claims by default to stop griefing.
    * *Admins:* Must use `/agadmin bypass` to WorldEdit inside player claims.
    * *Players:* Generally cannot use WorldEdit inside their own claims unless you explicitly grant bypass permissions (not recommended).
* **Custom Chat Plugins:** If you use a plugin that aggressively formats chat (like *VentureChat* or *ChatControl*), it *might* override the AegisGuard "Channel" feature. You may need to tweak listener priorities in their configs.
* **Heavy Hologram Plugins:** AegisGuard sends packet-based titles/holograms for visuals. While generally compatible, running heavy hologram plugins alongside might cause visual clutter in spawn areas.