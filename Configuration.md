# ⚙️ Configuration Guide

The `config.yml` is the heart of AegisGuard. This guide explains every section so you can tailor the plugin to your server's needs.

> **⚠️ Important:** After making changes, run `/agadmin reload` or restart your server.

---

## 💾 Storage Settings
Choose how AegisGuard saves data.
* **`yml`**: Simple flat files. Good for small servers.
* **`mysql`**: Database storage. Required for **Wilderness Revert** and high-performance servers.

```yaml
storage:
  type: "yml" # or "mysql"
  
  database:
    file: "aegisguard.db" # For SQLite
    
    # MySQL Connection Details
    host: "localhost"
    port: 3306
    database: "aegisguard"
    username: "root"
    password: "password"