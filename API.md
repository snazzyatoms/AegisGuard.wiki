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
```
1. Check if a Location is inside a Plot

Location loc = player.getLocation();
Plot plot = api.store().getPlotAt(loc);

if (plot != null) {
    player.sendMessage("You are standing in " + plot.getOwnerName() + "'s plot!");
}

```

