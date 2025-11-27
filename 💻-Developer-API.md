# 💻 Developer API

**AegisGuard** exposes a friendly API so you can integrate land protection, plots, and zones directly into your own plugins.

---

## 🔧 Dependency Setup

Add **AegisGuard** to your project.  
Use `provided` (Maven) or `compileOnly` (Gradle), since the plugin is already loaded by the server.

### Maven (pom.xml)

```xml
<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>

repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly("com.aegisguard:AegisGuard:1.1.0")
}


🚀 Accessing the API

AegisGuard uses a singleton-style access pattern.
You can grab the main plugin instance using the static plugin field.
import com.aegisguard.AegisGuard;

// Get the API instance
AegisGuard api = AegisGuard.plugin;


🛠️ Common Examples
1️⃣ Check if a Location is inside a Plot

Retrieve a plot from a Bukkit Location.
Returns null if the land is unclaimed.

import org.bukkit.Location;
import org.bukkit.entity.Player;
import com.aegisguard.AegisGuard;
import com.aegisguard.model.Plot; // Adjust package as needed

Player player = ...;
AegisGuard api = AegisGuard.plugin;

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}


2️⃣ Check Player Permissions in a Plot

Check if a player can build, interact, or open containers in a plot.

Note: Role hierarchy (Owner → Member → Guest) is handled by the API.

import org.bukkit.block.Block;
import org.bukkit.entity.Player;
import com.aegisguard.AegisGuard;
import com.aegisguard.model.Plot; // Adjust package as needed

Player player = ...;
Block block = ...;
AegisGuard api = AegisGuard.plugin;

Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed: run your logic here
    } else {
        // Denied: cancel event or send a message
        player.sendMessage("You cannot build here.");
    }
}


3️⃣ Create a Plot Programmatically

You can claim land via code.
The API handles indexing and saving to the storage backend.

import java.util.UUID;
import org.bukkit.Location;
import org.bukkit.World;
import org.bukkit.entity.Player;
import com.aegisguard.AegisGuard;

Player player = ...;
World world = player.getWorld();
AegisGuard api = AegisGuard.plugin;

UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Creates the plot and saves it
api.store().createPlot(ownerUUID, corner1, corner2);


4️⃣ Modify Plot Flags

Modify protection flags such as PvP or Flight.

⚠️ Important: Call setDirty(true) so changes are written to disk/DB on the next save cycle.

import org.bukkit.Location;
import com.aegisguard.AegisGuard;
import com.aegisguard.model.Plot; // Adjust package as needed

Location loc = ...;
AegisGuard api = AegisGuard.plugin;

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);

    // Turn on Flight (Requires v1.0.2+)
    plot.setFlag("fly", true);

    // Mark store as dirty to ensure persistence
    api.store().setDirty(true);
}


5️⃣ Check for Sub-Claims (Zones) – v1.1.0+

Check if a location is inside a rented Zone (e.g., shop/apartment inside a parent plot).

import org.bukkit.block.Block;
import org.bukkit.entity.Player;
import org.bukkit.Bukkit;
import com.aegisguard.model.Plot;
import com.aegisguard.model.Zone; // Adjust package as needed

Player player = ...;
Block block = ...;
Plot plot = ...; // e.g., from api.store().getPlotAt(block.getLocation())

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

Always treat AegisGuard as the “source of truth” for land/plot permissions.

Prefer using the API for checks instead of re-implementing your own region logic.

When in doubt, start with:
AegisGuard api = AegisGuard.plugin;

and explore api.store() in your IDE for more helpers.


If you tell me what events you’ve exposed (e.g. `PlotEnterEvent`, `PlotCreateEvent`, etc.), I can add a polished **Event Listening** section right under the examples.


