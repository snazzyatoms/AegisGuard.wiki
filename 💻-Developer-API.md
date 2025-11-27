🔧 Dependency Setup
Add AegisGuard to your project. Use provided (Maven) or compileOnly (Gradle), as the plugin is already loaded by the server.

Maven (pom.xml)
XML

<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
Gradle (build.gradle)
Groovy

repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly "com.aegisguard:AegisGuard:1.1.0"
}
🚀 Accessing the API
AegisGuard uses a singleton access pattern. You can retrieve the main plugin instance via the static plugin field.

Java

import com.aegisguard.AegisGuard;

// Get the API instance
AegisGuard api = AegisGuard.plugin;
🛠️ Common Examples
1️⃣ Check if a Location is inside a Plot
Retrieve a plot from a Bukkit Location. Returns null if the land is unclaimed.

Java

import org.bukkit.Location;
import com.aegisguard.model.Plot; 

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}
2️⃣ Check Player Permissions
Check if a player has rights to build, interact, or open containers.

Note: The API handles role hierarchy (Owner → Member → Guest) automatically.

Java

import com.aegisguard.model.Plot;

Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // Pass the 'api' instance if required by the method signature
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed: run your logic here
    } else {
        // Denied: cancel event or send a message
        player.sendMessage("You cannot build here.");
    }
}
3️⃣ Create a Plot Programmatically
You can claim land via code. The API handles indexing and saving to the storage backend automatically.

Java

import java.util.UUID;
import org.bukkit.Location;

UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Creates the plot and saves it to the database/file
api.store().createPlot(ownerUUID, corner1, corner2);
4️⃣ Modify Plot Flags
Modify protection flags such as PvP or Flight.

⚠️ Important: You must call setDirty(true) so changes are written to disk/DB on the next save cycle.

Java

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);

    // Turn on Flight (Requires v1.0.2+)
    plot.setFlag("fly", true);

    // Mark store as dirty to ensure persistence
    api.store().setDirty(true);
}
5️⃣ Check for Sub-Claims (Zones) v1.1.0+
Check if a location is inside a rented Zone (e.g., a shop or apartment inside a parent plot).

Java

import com.aegisguard.model.Zone;

// Retrieve the plot first
Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    Zone zone = plot.getZoneAt(block.getLocation());

    if (zone != null) {
        if (zone.isRented()) {
            String renterName = Bukkit.getOfflinePlayer(zone.getRenter()).getName();
            player.sendMessage("This area is rented by: " + renterName);
        } else {
            player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
        }
    }
}
📌 Tips for Plugin Developers
Source of Truth: Always treat AegisGuard as the authority for land/plot permissions.

Don't reinvent the wheel: Prefer using the API for checks instead of re-implementing your own region logic.

Exploration: When in doubt, start with AegisGuard api = AegisGuard.plugin; and explore api.store() in your IDE to find helper methods.

✂️ Copy Raw Markdown (Paste into GitHub Wiki)
Markdown

# 💻 Developer API

**AegisGuard** exposes a robust API that allows developers to integrate land protection, plots, and zones directly into their own plugins.

---

## 🔧 Dependency Setup

Add **AegisGuard** to your project. Use `provided` (Maven) or `compileOnly` (Gradle), as the plugin is already loaded by the server.

### Maven (`pom.xml`)
```xml
<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
Gradle (build.gradle)
Groovy

repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly "com.aegisguard:AegisGuard:1.1.0"
}
🚀 Accessing the API
AegisGuard uses a singleton access pattern. You can retrieve the main plugin instance via the static plugin field.

Java

import com.aegisguard.AegisGuard;

// Get the API instance
AegisGuard api = AegisGuard.plugin;
🛠️ Common Examples
1️⃣ Check if a Location is inside a Plot
Retrieve a plot from a Bukkit Location. Returns null if the land is unclaimed.

Java

import org.bukkit.Location;
import com.aegisguard.model.Plot; 

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}
2️⃣ Check Player Permissions
Check if a player has rights to build, interact, or open containers.

Note: The API handles role hierarchy (Owner → Member → Guest) automatically.

Java

import com.aegisguard.model.Plot;

Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // Pass the 'api' instance if required by the method signature
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed: run your logic here
    } else {
        // Denied: cancel event or send a message
        player.sendMessage("You cannot build here.");
    }
}
3️⃣ Create a Plot Programmatically
You can claim land via code. The API handles indexing and saving to the storage backend automatically.

Java

import java.util.UUID;
import org.bukkit.Location;

UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Creates the plot and saves it to the database/file
api.store().createPlot(ownerUUID, corner1, corner2);
4️⃣ Modify Plot Flags
Modify protection flags such as PvP or Flight.

⚠️ Important: You must call setDirty(true) so changes are written to disk/DB on the next save cycle.

Java

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);

    // Turn on Flight (Requires v1.0.2+)
    plot.setFlag("fly", true);

    // Mark store as dirty to ensure persistence
    api.store().setDirty(true);
}
5️⃣ Check for Sub-Claims (Zones) v1.1.0+
Check if a location is inside a rented Zone (e.g., a shop or apartment inside a parent plot).

Java

import com.aegisguard.model.Zone;

// Retrieve the plot first
Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    Zone zone = plot.getZoneAt(block.getLocation());

    if (zone != null) {
        if (zone.isRented()) {
            String renterName = Bukkit.getOfflinePlayer(zone.getRenter()).getName();
            player.sendMessage("This area is rented by: " + renterName);
        } else {
            player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
        }
    }
}
📌 Tips for Plugin Developers
Source of Truth: Always treat AegisGuard as the authority for land/plot permissions.

Don't reinvent the wheel: Prefer using the API for checks instead of re-implementing your own region logic.

Exploration: When in doubt, start with AegisGuard api = AegisGuard.plugin; and explore api.store() in your IDE to find helper methods.


### Next Step
When you are ready to document the events (like `PlotEnterEvent`), just paste the class names or basic details here, and I'll generate the **Events** section for you.