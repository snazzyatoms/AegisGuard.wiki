# ❓ Frequently Asked Questions

### Q: Is AegisGuard compatible with Folia?
> **Yes.** AegisGuard is natively designed for Folia's threaded region system. It uses the `GlobalRegionScheduler` to ensure zero-lag protection on multi-threaded servers. It also works perfectly on standard Paper and Spigot servers.

### Q: Does it work on older versions (1.8 - 1.12)?
> **No.** AegisGuard is built for the modern Minecraft ecosystem (1.16+). We utilize modern APIs to ensure high performance and stability. We do not plan to support legacy versions.

### Q: Can I disable the Economy features?
> **Yes.** If **Vault** is not installed, or if `upkeep` is disabled in `config.yml`, the plugin automatically enters **"Free Mode."**
> * Claims will be free to create.
> * Claims will never expire due to unpaid taxes.

### Q: My Dynmap markers aren't showing?
If your map is empty, check these three steps:
1.  Ensure you have `hooks.dynmap.enabled: true` in your `config.yml`.
2.  **Restart the server.** Dynmap hooks require a full startup cycle to register correctly; `/reload` often breaks them.
3.  Run `/dynmap fullrender` if the map tiles themselves are black.

### Q: How do I enable the "Wilderness Revert"?
> This feature requires **MySQL** or **SQLite** to be enabled in `config.yml`. It is disabled by default on flat-file (YAML) storage to prevent server lag, as logging every block break in a text file is too slow for production servers.

### Q: Can I customize the "Aegis Scepter"?
> **Yes.** You can change the name, lore, and even the item type (e.g., from a Golden Hoe to a Stick) in the `config.yml`. The plugin uses NBT tags to identify the tool, so players cannot craft it themselves.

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