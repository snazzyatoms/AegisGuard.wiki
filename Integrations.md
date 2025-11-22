---

### 🗺️ Page 7: Integrations & Compatibility (`Integrations.md`)
*The "Green Light / Red Light" list.*

```markdown
# 🗺️ Integrations & Compatibility

AegisGuard is designed to play nicely with the modern Minecraft ecosystem, but like any powerful shield, it cannot be wielded alongside another shield.

## ✅ Supported Plugins (Green Light)
These plugins are natively supported or highly recommended.

| Plugin | Function | Notes |
| :--- | :--- | :--- |
| **Vault** | Economy | **Required** for Marketplace, Upkeep, and Auctions. |
| **EssentialsX** | Economy Provider | Works perfectly via Vault. |
| **Dynmap** | Web Map | Automatically renders plot borders (Green = Player, Red = Server). |
| **BlueMap** | Web Map | Supported via standard markers. |
| **PlaceholderAPI** | Chat formatting | Use `%aegis_owner%` or `%aegis_plot%` in chat/tab. |
| **LuckPerms** | Permissions | The recommended permission manager. |
| **WorldGuard** | Global Flags | You can use WG for global regions (like Spawn) alongside AegisGuard. |
| **Multiverse** | World Management | Fully compatible. |

---

## ❌ Incompatible Plugins (Red Light)
**Do NOT install these alongside AegisGuard.**
Running two land-protection plugins simultaneously causes "Event Conflicts" (the plugins fight over who handles the block break).

* ⛔ **GriefPrevention:** Uses a similar "Golden Shovel" mechanic. Will conflict immediately.
* ⛔ **Lands:** Similar chunk-based system. Incompatible.
* ⛔ **Towny / Factions:** These modify chat and land events heavily. Not recommended.
* ⛔ **Residence:** Conflicting selection tool logic.
* ⛔ **RedProtect:** Conflicting region logic.

> **Rule of Thumb:** If the plugin allows players to claim land via a tool or command, it is **NOT** compatible.

---

## ⚠️ "Use with Caution"
* **Custom Chat Plugins:** If you use a plugin that aggressively formats chat (like *VentureChat*), it *might* override the AegisGuard "Channel" feature. You may need to tweak priorities.
* **Hologram Plugins:** AegisGuard sends packets for visuals. Heavy hologram plugins generally work fine, but watch for visual clutter.