⚙️ Configuration GuideThe config.yml is the heart of AegisGuard. This guide explains every section so you can tailor the plugin to your server's needs.⚠️ Important: After making changes, run /agadmin reload or restart your server.💾 Storage SettingsChoose how AegisGuard saves data.yml: Simple flat files. Recommended for small servers or testing.mysql: Database storage. Required for high-performance servers and the Wilderness Revert feature.storage:
  # Options: 'yml' or 'mysql'
  type: "mysql"
  
  database:
    # Only used if type is 'yml' (SQLite)
    file: "aegisguard.db"
    
    # MySQL Connection Details (Required if type is 'mysql')
    host: "localhost"
    port: 3306
    database: "aegisguard"
    username: "root"
    password: "password"
    useSSL: false
💱 Universal Currency (New in v1.1.0)Decide exactly what players pay with for different actions. You are not limited to just money!Options: VAULT (Money), EXP (Points), LEVEL (XP Levels), ITEM (Diamonds/Emeralds).currencies:
  claiming: VAULT  # Buying land costs Money
  resizing: VAULT  # Expanding land costs Money
  flight: EXP      # Buying Flight costs XP Points
  biomes: VAULT    # Changing Biomes costs Money
  leveling: LEVEL  # Leveling up a plot costs XP Levels
💰 Economy & UpkeepManage the flow of money on your server.economy:
  enabled: true
  
  # Base cost to claim a new plot
  claim_cost: 100.0
  
  # Feature Costs (Set to 0.0 to make free)
  flag_costs:
    fly: 5000.0

upkeep:
  enabled: true
  # How often to tax players (in hours)
  check_interval_hours: 24
  # Tax cost per interval
  cost_per_plot: 100.0
  # Days before an unpaid plot is seized and sent to Auction
  grace_period_days: 7
🏗️ Zoning & Leveling (Empire Building)Configure the new progression mechanics.zoning:
  enabled: true
  # Max sub-claims (rental zones) a player can create per plot
  max_zones_per_plot: 10
  # If true, landlord keeps 100% of rent. If false, server taxes apply.
  landlord_gets_full_rent: true

leveling:
  enabled: true
  # Cost formula: base_cost * level * multiplier
  base_cost: 1000.0
  max_level: 50
  
  # Buffs unlocked at specific levels for all members
  rewards:
    2:
      - "EFFECT:SPEED:1"      # Speed I
    5:
      - "FLAG:fly"            # Unlocks Flight Flag capability
    10:
      - "EFFECT:REGENERATION:1"
🛡️ Protection DefaultsThese settings control the flags for NEW claims. Changing these does not affect existing plots.protections:
  pvp_protection: true        # Prevent PvP?
  no_mobs_in_claims: true     # Prevent Mob Spawning?
  container_protection: true  # Lock chests?
  fire-spread: true           # Stop fire spread?
  piston-use: true            # Block pistons crossing borders?
  tnt-damage: true            # Block explosion damage?
  
  # New v1.1.0 Defaults
  fly: false                  # Is flight enabled by default?
  entry: true                 # Is the plot public by default?
🧩 Admin OptionsSecurity and management settings for server staff.admin:
  # If true, OPs have full access. 
  # If false, OPs need 'aegis.admin' permission to bypass protections.
  trust_operators: true
  
  # Allow admins to generate infinite Server Zones via GUI/Wand?
  allow_server_plot_creation: true
  
  # Automatically delete plots of banned players?
  auto_remove_banned: false
🌍 Per-World RulesDisable claiming or change costs in specific worlds (e.g., Resource Worlds or Hubs).claims:
  per_world:
    # Nether configuration
    world_nether:
      allow_claims: true
      vault_cost: 500.0      # More expensive in Nether
      max_claims_per_player: 1
    
    # End configuration
    world_the_end:
      allow_claims: false    # No claiming allowed here
