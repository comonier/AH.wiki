# 📂 Configuration Files

The AH plugin uses several YAML files to store settings, translations, and the item database.

### ⚙️ config.yml
This is the main configuration file located in `/plugins/AH/config.yml`.


| Path | Default | Description |
|:--- |:--- |:--- |
| `language` | `pt` | Sets the language file to use (`pt` or `en`). |
| `debug-mode` | `false` | Enables extra console logs for troubleshooting. |
| `discord-webhook` | `""` | The URL for your Discord channel webhook. |
| `auction.expire-time-hours` | `48` | How long (in hours) an item stays active before expiring. |
| `auction.selling-tax` | `0.05` | Tax taken from the sale (0.05 = 5%). |
| `auction.minimum-price` | `10.0` | Lowest price allowed for any `/ah sell` listing. |
| `auction.max-items-per-player` | `28` | Max active listings a single player can have. |
| `gui.main-menu-title` | `&8Auction House` | Title displayed in the main category menu. |

---

### 💬 Translation Files (`messages_pt.yml` / `messages_en.yml`)
These files contain every string shown in chat and menus. 
*   **Variable Support:** Some messages support placeholders like `{player}`, `{price}`, and `{amount}` depending on the context.
*   **Color Codes:** Fully supports standard Minecraft color codes (e.g., `&e`, `&l`, `&6`).

---

### 🗄️ Database Files
> [!WARNING]
> Do not edit these files while the server is running unless you are an advanced user.

*   **`auctions.yml`**: Stores all currently active items, including NBT data and Claim Blocks.
*   **`expired.yml`**: Safe storage for items waiting to be reclaimed by players.
*   **`sold.yml`**: Historical log of every item sold on your server.
*   **`purchases.yml`**: Historical log of player purchases for audit purposes.

---
[🏠 Back to Home](https://github.com)
