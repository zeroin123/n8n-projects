# 🛒 Amazon Price Tracker Bot

A Telegram bot built with **n8n** that tracks Amazon product prices and sends real-time alerts when prices drop below your target threshold. Manage your watchlist entirely through Telegram commands and let the bot do the monitoring for you.

![n8n](https://img.shields.io/badge/n8n-workflow%20automation-orange)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-blue)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-green)

---

## How It Works

The project runs on two n8n workflows:

**Telegram Bot** — listens for commands and manages your product watchlist via Google Sheets.

**Price Monitor** — runs every 6 hours, scrapes Amazon product pages, compares prices against your thresholds, and sends Telegram alerts when a price drops.

```
User sends /add ──► Bot saves product to Google Sheets
                          │
         Every 6 hours ◄──┘
                │
     Fetch Amazon page for each product
                │
         Parse price from HTML
                │
      Price ≤ threshold? ──► Send Telegram alert
                │
      Log price history to Sheets
```

---

## Features

- **Telegram commands** — `/add`, `/list`, `/remove`, `/help` to manage tracked products
- **Automatic monitoring** — checks prices every 6 hours on a schedule
- **Price drop alerts** — instant Telegram notification with product link and savings amount
- **Price history logging** — every price check is recorded for trend analysis
- **Rate limiting** — randomized 2–5 second delays between requests to avoid IP blocks
- **Multi-pattern parsing** — tries 6 different regex patterns to extract prices from Amazon's varying page structures
- **Soft-delete** — removed products are marked inactive (not deleted), preserving your data
- **Error resilience** — if one product page fails to load, the workflow continues checking the rest

---

## Bot Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/add`  | Track a new product | `/add Sony WH-1000XM5 \| https://amazon.com/dp/B0B5XJ3K9L \| 299` |
| `/list` | View all tracked products with current prices and status | `/list` |
| `/remove` | Stop tracking a product by its ID | `/remove sony_wh-1000xm5_1711234567890` |
| `/help` | Show available commands | `/help` |

---

## Architecture

### Workflow 1: Telegram Bot (`price-tracker-bot.json`)

```
Telegram Trigger ► Parse Command ► Route Command
                                      ├─► /add    ► Sheets - Add Product ► Confirm
                                      ├─► /list   ► Sheets - Read ► Format List ► Send
                                      ├─► /remove ► Sheets - Lookup ► Soft Delete ► Confirm
                                      ├─► /help   ► Send Help Message
                                      └─► unknown ► Send Error Message
```

### Workflow 2: Price Monitor (`price-tracker-monitor.json`)

```
Schedule (6hr) ► Read All Products ► Filter Active ► Loop Over Products
    ┌───────────────────────────────────────────────────────┘
    ▼
Rate Limit Delay ► HTTP Fetch Page ► Parse Price ► IF Price Drop
                                                      ├─ True  ► Telegram Alert ► Log Alert
                                                      └─ False ► Log Price History
                                                                      ▼
                                                          Update Product Price ► Done
```

### Data Storage (Google Sheets)

| Sheet | Purpose |
|-------|---------|
| `Products` | Active watchlist with thresholds and current prices |
| `Price History` | Timestamped log of every price check |
| `Alerts Log` | Record of every price drop notification sent |

---

## Prerequisites

- [n8n](https://n8n.io/) (self-hosted, local or server)
- A Telegram account
- A Google account with Sheets access

---

## Setup

### 1. Create a Telegram Bot

1. Open Telegram and message **@BotFather**
2. Send `/newbot`, choose a name and username
3. Copy the **bot token** (format: `1234567890:ABCdefGHIjklMNOpqrsTUVwxyz`)
4. Open a chat with your bot and send `/start`
5. Get your **chat ID** by visiting:
   ```
   https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
   ```
   Look for `"chat":{"id":123456789}` in the response.

### 2. Set Up Google Sheets

Create a new spreadsheet with three tabs:

**Products** — columns: `id`, `name`, `url`, `price_threshold`, `current_price`, `last_checked`, `user_chat_id`, `active`

**Price History** — columns: `timestamp`, `product_id`, `product_name`, `price`

**Alerts Log** — columns: `timestamp`, `product_id`, `product_name`, `price_found`, `threshold`, `savings`, `chat_id`

Copy the **Spreadsheet ID** from the URL (the string between `/d/` and `/edit`).

### 3. Configure n8n Credentials

In n8n, add two credentials:

- **Telegram API** — paste your bot token
- **Google Sheets OAuth2** — follow the OAuth flow to connect your Google account

### 4. Import Workflows

1. In n8n, go to **Workflows → Import from File**
2. Import `price-tracker-bot.json`
3. Import `price-tracker-monitor.json`

### 5. Update Placeholders

In both workflows:

- Replace `YOUR_SPREADSHEET_ID` in every Google Sheets node with your actual spreadsheet ID
- Re-select your Telegram and Google Sheets credentials in each node (n8n doesn't auto-link credentials on import)

### 6. Activate

1. Toggle both workflows to **Active**
2. Send `/start` to your bot on Telegram — you should receive the help message

---

## Project Structure

```
├── price-tracker-bot.json       # Telegram command handler workflow
├── price-tracker-monitor.json   # Scheduled price monitoring workflow
├── SETUP_GUIDE.md               # Detailed setup instructions
└── README.md
```

---

## Design Decisions

**Soft-delete over row deletion** — removing Google Sheets rows by index is fragile and error-prone. Marking products as `active: false` is more reliable and provides an audit trail.

**Multi-pattern regex parsing** — Amazon uses different HTML structures for prices across product types and page layouts. The parser tries 6 patterns to maximize extraction success.

**Rate limiting with jitter** — a fixed delay is easy to fingerprint. Random 2–5 second delays between requests mimic human browsing patterns.

**`continueOnFail` on HTTP requests** — one failed product page shouldn't stop the entire monitoring run. The workflow continues checking remaining products.

**Google Sheets as database** — for a portfolio project, Sheets is free, visual, and requires zero database setup. It also makes price history easy to chart.

---

## Limitations and Production Considerations

Amazon actively blocks automated scraping. The direct HTTP approach works for portfolio demos when running from a residential IP with realistic headers and rate limiting. For production use, consider replacing the HTTP Fetch node with a dedicated API:

- [Rainforest API](https://www.rainforestapi.com/) — Amazon-specific price and product data
- [Keepa API](https://keepa.com/) — Amazon price history
- [ScraperAPI](https://www.scraperapi.com/) — proxy-based web scraping
- [Bright Data](https://brightdata.com/) — rotating proxy network

To swap in an API, replace the `HTTP - Fetch Product Page` node with an HTTP Request to the API endpoint and update the `Parse Price` code node to match the new response format.

---

## Possible Extensions

- **Price trend charts** — use the Price History sheet to generate visual price graphs
- **Multi-retailer support** — detect URL domain and apply different parsing logic per retailer
- **AI-powered parsing** — replace regex with an LLM agent to extract prices from any page structure
- **Inline Telegram buttons** — add callback query handling for mute/remove actions directly from alert messages
- **Budget tracker** — aggregate total potential savings across all tracked products
- **Duplicate detection** — check if a URL is already being tracked before adding it

---

## Built With

- [n8n](https://n8n.io/) — workflow automation
- [Telegram Bot API](https://core.telegram.org/bots/api) — user interface
- [Google Sheets API](https://developers.google.com/sheets/api) — data storage

---

## License

This project is open source and available under the [MIT License](LICENSE).
