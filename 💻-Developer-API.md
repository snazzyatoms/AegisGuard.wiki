💻 Developer APIAegisGuard exposes a robust API for developers to integrate land protection and economy features into their own plugins.🔧 Dependency SetupMaven<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
GradlecompileOnly("com.aegisguard:AegisGuard:1.1.0")
🚀 Accessing the APIAegisGuard follows a Singleton pattern. You can access the main instance via the static field.import com.aegisguard.AegisGuard;

AegisGuard api = AegisGuard.plugin;
🛠️ Common Examples1. Check if a Location is inside a PlotLocation loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
}
2. Check Player PermissionsCheck if a player has rights to build, interact, or open containers in a specific location.Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // The plugin handles role checks (Owner, Member, Guest) automatically.
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed
    } else {
        // Denied
    }
}
3. Create a Plot ProgrammaticallyUUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Create the plot (automatically saves to DB/YML and handles indexing)
api.store().createPlot(ownerUUID, corner1, corner2);
4. Modify Plot FlagsPlot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);
    
    // Turn on Flight (New in v1.0.2)
    plot.setFlag("fly", true);
    
    // Save changes to disk/database
    api.store().setDirty(true);
}
5. Check for Sub-Claims (Zones) [v1.1.0+]// Check if a specific block location is inside a rented sub-zone
Zone zone = plot.getZoneAt(block.getLocation());

if (zone != null) {
    if (zone.isRented()) {
        player.sendMessage("This area is rented by: " + Bukkit.getOfflinePlayer(zone.getRenter()).getName());
    } else {
        player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
    }
}
