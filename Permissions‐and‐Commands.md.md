# 🔐 Permissions & Commands

## Player Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag wand` | `aegis.wand` | Get the claiming tool. |
| `/ag claim` | `aegis.claim` | Claim current selection. |
| `/ag unclaim` | `aegis.unclaim` | Delete current claim. |
| `/ag menu` | `aegis.menu` | Open the main GUI. |
| `/ag setspawn` | `aegis.setspawn` | Set plot teleport point. |
| `/ag home` | `aegis.home` | Teleport to plot spawn. |
| `/ag chat` | `aegis.chat` | Toggle plot chat channel. |

## Economy Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/ag sell <price>` | `aegis.sell` | List plot for sale. |
| `/ag unsell` | `aegis.unsell` | Remove from market. |
| `/ag market` | `aegis.market` | View the marketplace. |
| `/ag auction` | `aegis.auction` | View the auction house. |

## Admin Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/agadmin menu` | `aegis.admin` | Open Admin Control Panel. |
| `/agadmin reload` | `aegis.admin` | Reload config/messages. |
| `/agadmin bypass` | `aegis.bypass` | Break/Build in any claim. |

## Recommended LuckPerms Setup
**Group: default**
```yaml
- aegis.use
- aegis.wand
- aegis.claim
- aegis.menu
- aegis.market
- aegis.auction

Group: admin
- aegis.admin
- aegis.bypass