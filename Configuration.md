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