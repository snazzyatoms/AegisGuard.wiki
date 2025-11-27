# 💻 Developer API

AegisGuard exposes a robust API that allows developers to integrate land protection, plots, and zones directly into their own plugins.

---

## 🔧 Dependency Setup

Add **AegisGuard** to your project.  
Use `provided` (Maven) or `compileOnly` (Gradle), as the plugin is already loaded by the server.

---

### 🟦 Maven (pom.xml)

```xml
<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

### 🟩 Gradle (Kotlin DSL)
```
compileOnly("com.aegisguard:AegisGuard:1.1.0")

```

### 🚀 Accessing the API
```
AegisGuard follows a Singleton pattern. You can access the main instance via the static field.

import com.aegisguard.AegisGuard;

AegisGuard api = AegisGuard.plugin;

```

### 🛠️ Common Examples

---

### 1️⃣ Check if a Location is inside a Plot

```java
Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
} else {
    player.sendMessage("This land is wild/unclaimed.");
}

```
2️⃣ Check Player Permissions in a Plot
Check if a player has rights to build, interact, or open containers in a specific location.
```
Plot plot = api.store().getPlotAt(block.getLocation());

if (plot != null) {
    // Check if player has BUILD permission in this plot
    // The plugin handles role checks (Owner, Member, Guest) automatically.
    if (plot.hasPermission(player.getUniqueId(), "BUILD", api)) {
        // Allowed
    } else {
        // Denied
    }
}

```
3️⃣ Create a Plot Programmatically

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

// Create and save the plot
api.store().createPlot(ownerUUID, corner1, corner2);
```
4️⃣ Modify Plot Flags

⚠️ Call setDirty(true) after modifying flags so the storage layer persists the update.

import org.bukkit.Location;
import com.aegisguard.AegisGuard;
import com.aegisguard.model.Plot;

Location loc = ...;
AegisGuard api = AegisGuard.plugin;

Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    plot.setFlag("pvp", false);
    plot.setFlag("fly", true);
    api.store().setDirty(true);
}
```
5️⃣ Work with Zones (Sub-Claims) – v1.1.0+

import org.bukkit.block.Block;
import org.bukkit.entity.Player;
import org.bukkit.Bukkit;
import com.aegisguard.model.Plot;
import com.aegisguard.model.Zone;

Player player = ...;
Block block = ...;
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

```
### 📌 Tips for Developers

AegisGuard is the source of truth for all land/permission checks.

Use plot.hasPermission() rather than recreating logic.

Explore the API with:
```
AegisGuard api = AegisGuard.plugin;
```

