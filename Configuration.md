# ⚙️ Configuration Guide

The `config.yml` is the heart of AegisGuard. This guide explains every section so you can tailor the plugin to your server's needs.

> **⚠️ Important:** After making changes, run `/agadmin reload` or restart your server.

---

## 💾 Storage Settings
Choose how AegisGuard saves data.
```yaml
storage:
  # Options: 'yml' (Flat file) or 'sql' (MySQL/SQLite)
  # Use 'sql' if you want to enable the Wilderness Revert feature.
  type: "yml"
  
  # Only required if type is 'sql'
  mysql:
    host: "localhost"
    port: 3306
    database: "aegisguard"
    username: "root"
    password: "password"

💰 Economy & Upkeep
Manage the flow of money. Requires Vault.

economy:
  enabled: true
  
  # Cost to claim a new plot
  claim_cost: 100.0
  
upkeep:
  enabled: true
  # How often to tax players (in hours)
  check_interval_hours: 24
  # Cost per interval
  cost: 10.0
  # Days before an unpaid plot is sent to Auction
  grace_period_days: 3

🛡️ Protection Defaults
These control what happens on a new plot before the owner changes anything.

protection_defaults:
  pvp: false           # Can players fight?
  mob_spawning: false  # Do monsters spawn?
  creeper_grief: false # Do explosions break blocks?
  fire_spread: false   # Does fire jump?

🔍 Visuals
Configure the particle effects.

visualization:
  enabled: true
  # Default particle for borders (FLAME, HEART, VILLAGER_HAPPY, etc.)
  particle: "FLAME"
  # How long the border stays visible (in seconds)
  duration: 15

🌍 Per-World Rules
Disable claiming in specific worlds (like Hubs or Minigames).

world_rules:
  world_nether:
    allow_claims: true
  spawn_hub:
    allow_claims: false  # No one can claim here

