[CENTER][SIZE=6][B][COLOR=#00d2ff]🔐 Permissions & Commands[/COLOR][/B][/SIZE]
[I]Complete registry for AegisGuard v1.0.2+[/I][/CENTER]

________________________________________________________

[SIZE=5][B][COLOR=#2ecc71]🏠 Player Essentials[/COLOR][/B][/SIZE]
[I]Basic commands for managing your claim.[/I]

[CODE]
/ag wand          - Receive the Aegis Scepter (Claim Tool).
/ag claim         - Claim the selected area.
/ag unclaim       - Delete the claim you are standing in.
/ag menu          - Open the main GUI (Codex, Flags, Roles).
/ag resize <d> <#> - Expand/Shrink claim (e.g. /ag resize north 5).
/ag setspawn      - Set the teleport landing point.
/ag home          - Teleport to your plot's spawn.
/ag visit         - [NEW] Open the Travel System GUI.
/ag welcome <msg> - Set entry message.
/ag farewell <msg>- Set exit message.
[/CODE]

[B]Permissions:[/B]
[INDENT]aegis.use, aegis.wand, aegis.claim, aegis.unclaim, aegis.menu, aegis.resize, aegis.setspawn, aegis.home, aegis.visit, aegis.welcome, aegis.farewell[/INDENT]

________________________________________________________

[SIZE=5][B][COLOR=#e74c3c]🛡️ Plot Moderation[/COLOR][/B][/SIZE]
[I]Tools for owners to police their own land.[/I]

[CODE]
/ag kick <player>  - Teleport a player out of your plot to Spawn.
/ag ban <player>   - Permanently block a player from entering.
/ag unban <player> - Allow a banned player to enter again.
[/CODE]

[B]Permissions:[/B]
[INDENT]aegis.kick, aegis.ban, aegis.unban[/INDENT]

________________________________________________________

[SIZE=5][B][COLOR=#f1c40f]💰 Economy & Marketplace[/COLOR][/B][/SIZE]
[I]Buy, sell, and trade land.[/I]

[CODE]
/ag sell <price> - List your current plot on the Marketplace.
/ag unsell       - Remove your plot from the Marketplace.
/ag market       - Open the Global Marketplace GUI.
/ag auction      - Open the Auction House for expired plots.
[/CODE]

[B]Permissions:[/B]
[INDENT]aegis.sell, aegis.unsell, aegis.market, aegis.auction[/INDENT]

________________________________________________________

[SIZE=5][B][COLOR=#9b59b6]⚖️ Admin & Utility[/COLOR][/B][/SIZE]
[I]High-level control for Operators.[/I]

[CODE]
/ag consume        - Manually destroy the Scepter in your hand.
/ag setwarp <name> - [NEW] Set a plot as a Server Warp.
/ag delwarp <name> - [NEW] Remove a Server Warp.
/agadmin menu      - Open the Staff Control Panel.
/agadmin reload    - Reload config.yml and messages.yml.
/agadmin bypass    - Toggle Admin Mode (Break/Build in any claim).
[/CODE]

[B]Permissions:[/B]
[INDENT]aegis.consume, aegis.setwarp, aegis.delwarp, aegis.admin, aegis.bypass[/INDENT]

________________________________________________________

[SIZE=5][B][COLOR=#3498db]✅ Recommended LuckPerms Setup[/COLOR][/B][/SIZE]

[B]Group: [COLOR=#2ecc71]default[/COLOR] (Players)[/B]
[CODE]
- aegis.use
- aegis.wand
- aegis.claim
- aegis.unclaim
- aegis.menu
- aegis.resize
- aegis.home
- aegis.setspawn
- aegis.visit
- aegis.welcome
- aegis.farewell
- aegis.kick
- aegis.ban
- aegis.unban
- aegis.market
- aegis.sell
- aegis.unsell
- aegis.auction
[/CODE]

[B]Group: [COLOR=#e74c3c]admin[/COLOR] (Staff)[/B]
[CODE]
- aegis.admin
- aegis.bypass
- aegis.setwarp
- aegis.delwarp
- aegis.consume
[/CODE]

[CENTER]________________________________________________________

[SIZE=2][I]Forged by Aegis Divine.[/I][/SIZE][/CENTER]