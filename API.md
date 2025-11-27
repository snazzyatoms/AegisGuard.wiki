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

```java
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
```java
UUID ownerUUID = player.getUniqueId();
Location corner1 = new Location(world, 100, 64, 100);
Location corner2 = new Location(world, 120, 64, 120);

// Create the plot (automatically saves to DB/YML and handles indexing)
api.store().createPlot(ownerUUID, corner1, corner2);
```
4️⃣ Modify Plot Flags
```java
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    // Turn off PvP
    plot.setFlag("pvp", false);
    
    // Turn on Flight (New in v1.0.2)
    plot.setFlag("fly", true);
    
    // Save changes to disk/database
    api.store().setDirty(true);
}
```
5️⃣ Work with Zones (Sub-Claims) – v1.1.0+
```java
// Check if a specific block location is inside a rented sub-zone
Zone zone = plot.getZoneAt(block.getLocation());

if (zone != null) {
    if (zone.isRented()) {
        player.sendMessage("This area is rented by: " + Bukkit.getOfflinePlayer(zone.getRenter()).getName());
    } else {
        player.sendMessage("This area is for rent! Price: $" + zone.getRentPrice());
    }
}
```
⚠️ Events (Coming in v1.1.1)
We are currently working on a full Event API. The following events will be available soon:

PlotClaimEvent

PlotDeleteEvent

PlotEnterEvent

PlotLeaveEvent

PlotLevelUpEvent
```
---
### 📌 Tips for Developers

AegisGuard is the source of truth for all land/permission checks.

Use plot.hasPermission() rather than recreating logic.

Explore the API with:
```
AegisGuard api = AegisGuard.plugin;
```

