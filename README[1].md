# ⚾ MLB The Show 26 Discord Bot

A fully-featured Discord bot that brings **MLB The Show 26** Diamond Dynasty data straight to your server — player cards, team rosters, captain abilities, market prices, and live roster update alerts.

---

## Commands

| Command | Description |
|---|---|
| `/player name:<name>` | Look up a Diamond Dynasty card by player name |
| `/roster team:<team>` | Build a team's full DD roster (all cards, sorted by position) |
| `/captain [name]` | Browse captains and their tier boost abilities |
| `/profile username:<user>` | View online stats & recent match history |
| `/market name:<name>` | Check Community Market buy/sell prices |
| `/rosterupdate [id]` | Show the latest (or a specific) roster update changes |
| `/inventory username:<user>` | Browse a player's card collection |

---

## Setup

### 1. Prerequisites
- **Node.js 18+** — [nodejs.org](https://nodejs.org)
- A **Discord bot token** — [discord.com/developers](https://discord.com/developers/applications)

### 2. Create your Discord Application

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Click **New Application** → name it (e.g. "The Show Bot")
3. Go to **Bot** tab → click **Add Bot**
4. Under **Token** click **Copy** — this is your `DISCORD_TOKEN`
5. Copy your **Application ID** from the General Information tab — this is your `CLIENT_ID`
6. Under **Bot** → **Privileged Gateway Intents** — no extra intents needed
7. Go to **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Permissions: `Send Messages`, `Embed Links`, `Use Slash Commands`
   - Copy the generated URL and open it to invite the bot to your server

### 3. Get your Guild ID

Right-click your Discord **server name** → **Copy Server ID**  
(You need Developer Mode on: Settings → Advanced → Developer Mode ✅)

### 4. Install & Configure

```bash
git clone <your-repo>
cd mlb-the-show-bot
npm install

# Copy and fill in the config
cp .env.example .env
```

Edit `.env`:
```
DISCORD_TOKEN=your_bot_token_here
CLIENT_ID=your_application_id_here
GUILD_ID=your_server_id_here
THESHOW_BASE_URL=https://mlb26.theshow.com

# Optional: channel ID for automatic roster update announcements
# ROSTER_UPDATE_CHANNEL_ID=your_channel_id_here
```

### 5. Deploy Commands (run once)

```bash
npm run deploy
```

### 6. Start the Bot

```bash
npm start
# or for development with auto-restart:
npm run dev
```

---

## Roster Update Alerts (Optional)

To get automatic announcements whenever a new roster update drops:

1. Create or pick a text channel in your server (e.g. `#roster-updates`)
2. Right-click the channel → **Copy Channel ID**
3. Add it to your `.env`:
   ```
   ROSTER_UPDATE_CHANNEL_ID=123456789012345678
   ```
4. Restart the bot — it will check every 5 minutes and post when new updates arrive

---

## API Reference

All data is from the **MLB The Show 26 public API** — no auth required:

| Endpoint | Used by |
|---|---|
| `GET /apis/items.json` | `/player`, `/roster` |
| `GET /apis/item.json?uuid=` | card detail lookups |
| `GET /apis/captains.json` | `/captain` |
| `GET /apis/player_search.json` | `/profile` |
| `GET /apis/game_history.json` | `/profile` |
| `GET /apis/inventory.json` | `/inventory` |
| `GET /apis/listings.json` | `/market` |
| `GET /apis/listing.json?uuid=` | market detail |
| `GET /apis/roster_updates.json` | `/rosterupdate`, watcher |
| `GET /apis/roster_update.json?id=` | update detail |
| `GET /apis/meta_data.json` | future use |

---

## Hosting

For 24/7 uptime, deploy to any of these:

| Platform | Notes |
|---|---|
| [Railway](https://railway.app) | Free tier, easy GitHub deploy |
| [Fly.io](https://fly.io) | Free tier, global edge |
| [Render](https://render.com) | Free tier background worker |
| VPS (DigitalOcean, Linode) | Full control, ~$5/mo |

For Railway/Render, set your env vars in the dashboard and they'll auto-deploy on push.

---

## File Structure

```
mlb-the-show-bot/
├── src/
│   ├── index.js                  # Bot client, event handler, roster watcher
│   ├── deploy-commands.js        # One-time command registration script
│   ├── commands/
│   │   ├── player.js             # /player
│   │   ├── roster.js             # /roster
│   │   ├── captain.js            # /captain
│   │   ├── profile.js            # /profile
│   │   ├── market.js             # /market
│   │   ├── rosterupdate.js       # /rosterupdate
│   │   └── inventory.js          # /inventory
│   ├── embeds/
│   │   └── builders.js           # Shared embed builders & colours
│   └── utils/
│       └── theShowApi.js         # API wrapper (all 12 endpoints)
├── .env.example
├── package.json
└── README.md
```
