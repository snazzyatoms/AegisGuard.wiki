🔧 Dependency Setup
Add AegisGuard to your project. Note that the scope is provided (Maven) or compileOnly (Gradle) because the plugin will already be running on the server.

Maven
XML

<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
Gradle
Kotlin

repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly("com.aegisguard:AegisGuard:1.1.0")
}
🚀 Accessing the API
AegisGuard follows a Singleton pattern. You can access the main instance via the static plugin field.

Java

import com.aegisguard.AegisGuard;

// Get the instance
AegisGuard api = AegisGuard.plugin;
🛠️ Common Examples
1. Check if a Location is inside a Plot
Retrieve a plot based on a Bukkit Location. Returns null if the land is unclaimed.

Java

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}
2. Check Player Permissions
Check if a player has rights to build, interact, or open containers.

Note: The API handles role hierarchy (Owner > Member > Guest) automatically.

Java

Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // Pass the 'api' instance if required by your method signature
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed: Run your logic here
    } else {
        // Denied: Cancel event or send message
        player.sendMessage("You cannot build here.");
    }
}
3. Create a Plot Programmatically
You can claim land via code. The API handles indexing and saving to the database/YML automatically.

Java

UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Creates the plot and saves it
api.store().createPlot(ownerUUID, corner1, corner2);
4. Modify Plot Flags
Modify protection flags such as PvP or Flight.

⚠️ Important: You must call setDirty(true) to ensure changes are written to the disk/database during the next save cycle.

Java

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);
    
    // Turn on Flight (Requires v1.0.2+)
    plot.setFlag("fly", true);
    
    // Mark as dirty to ensure persistence
    api.store().setDirty(true);
}
5. Check for Sub-Claims (Zones) v1.1.0+
Check if a location is inside a rented Sub-Zone (e.g., a shop or apartment within a plot).

Java

Zone zone = plot.getZoneAt(block.getLocation());

if (zone != null) {
    if (zone.isRented()) {
        String renterName = Bukkit.getOfflinePlayer(zone.getRenter()).getName();
        player.sendMessage("This area is rented by: " + renterName);
    } else {
        player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
    }
}
✂️ Copy Raw Markdown (Paste this into GitHub)
Markdown

# 💻 Developer API

**AegisGuard** exposes a robust API for developers to integrate land protection and economy features directly into their own plugins.

## 🔧 Dependency Setup
Add AegisGuard to your project. Note that the scope is `provided` (Maven) or `compileOnly` (Gradle) because the plugin will already be running on the server.

### Maven
```xml
<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
Gradle
Kotlin

repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly("com.aegisguard:AegisGuard:1.1.0")
}
🚀 Accessing the API
AegisGuard follows a Singleton pattern. You can access the main instance via the static plugin field.

Java

import com.aegisguard.AegisGuard;

// Get the instance
AegisGuard api = AegisGuard.plugin;
🛠️ Common Examples
1. Check if a Location is inside a Plot
Retrieve a plot based on a Bukkit Location. Returns null if the land is unclaimed.

Java

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}
2. Check Player Permissions
Check if a player has rights to build, interact, or open containers.

Note: The API handles role hierarchy (Owner > Member > Guest) automatically.

Java

Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // Pass the 'api' instance if required by your method signature
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed: Run your logic here
    } else {
        // Denied: Cancel event or send message
        player.sendMessage("You cannot build here.");
    }
}
3. Create a Plot Programmatically
You can claim land via code. The API handles indexing and saving to the database/YML automatically.

Java

UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Creates the plot and saves it
api.store().createPlot(ownerUUID, corner1, corner2);
4. Modify Plot Flags
Modify protection flags such as PvP or Flight.

⚠️ Important: You must call setDirty(true) to ensure changes are written to the disk/database during the next save cycle.

Java

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);
    
    // Turn on Flight (Requires v1.0.2+)
    plot.setFlag("fly", true);
    
    // Mark as dirty to ensure persistence
    api.store().setDirty(true);
}
5. Check for Sub-Claims (Zones) v1.1.0+
Check if a location is inside a rented Sub-Zone (e.g., a shop or apartment within a plot).

Java

Zone zone = plot.getZoneAt(block.getLocation());

if (zone != null) {
    if (zone.isRented()) {
        String renterName = Bukkit.getOfflinePlayer(zone.getRenter()).getName();
        player.sendMessage("This area is rented by: " + renterName);
    } else {
        player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
    }
}

### Next Step
Do you have a custom Event system (like `PlotEnterEvent` or `PlotCreateEvent`)? If so, we should add a section called **"Event Listening"** to show developers how to hook into AegisGuard actions. Would you like me to draft that?