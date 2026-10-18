# Aika Yokina Bot - Complete Documentation

## Table of Contents
1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Features](#features)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Architecture](#architecture)
7. [Module Descriptions](#module-descriptions)
8. [Database Schema](#database-schema)
9. [API Integration](#api-integration)
10. [Development Guide](#development-guide)
11. [Troubleshooting](#troubleshooting)

---

## Overview

Aika Yokina is a Discord bot that serves as the mascot/OC (Original Character) for the BinRoom server. The bot's primary purpose is to strengthen the mascot's representation, bring it closer to members, and serve as the main information provider on the server's main page.

### Key Responsibilities
1. **Honeypot/Trap Channel Management**: Guards a specific channel to intercept dangerous accounts attempting to bombard crypto/phishing/scam links (especially those using Elon Musk or MrBeast profile pictures)
2. **AI Roleplay Chatbot**: Features an AI chatbot powered by Groq Qwen 3.8 27B that can converse with members in specific channels, maintaining Aika's persona

### Character Background
Aika Yokina is a server OC created through a collaborative effort. In April 2022, the owner attempted an online drawing challenge called "Let's Make an OC Challenge." Ten categories were filled by various members:

1. Species: Human (Yoga)
2. Gender: Female (Yogi)
3. Skin Color: White (Anwar)
4. Hair Color: Pink (Hadi)
5. Eye Color: Rainbow (Gilang, later changed to turquoise by owner)
6. Hair Style: Ponytail (Zian)
7. Clothing: School uniform (Gafen)
8. Personality: Cold (Anwar)
9. Accessories: Red hairclip (Yoga)
10. Pose in initial illustration: Sitting (Yoga)

### Name Philosophy
The name "Aika Yokina" was proposed by Ilham/ZeoTrix with the philosophy:
- **Aika**: A character who always radiates love and affection
- **Yokina**: A character who always brings cheerfulness to others

---

## Project Structure

```
aika-bot-v3/
├── bot.py                      # Main bot entry point
├── config.py                   # Centralized configuration (Pydantic Settings)
├── database.py                 # Database operations and migrations
├── card_api.py                 # FastAPI/NiceGUI card generation service
├── requirements.txt             # Python dependencies
├── pyproject.toml              # Project metadata and dependencies
├── .env.example               # Environment variables template
├── .env                        # Actual environment variables (not in git)
├── cogs/                       # Bot modules (extensions)
│   ├── aika_chatbot_ai/       # AI chatbot module
│   │   ├── ai_chatbot.py      # Core AI logic
│   │   ├── commands.py        # AI-related commands
│   │   ├── _config.py         # AI configuration
│   │   ├── _persona.py        # Persona definition
│   │   ├── _rate_limiter.py   # API rate limiting
│   │   ├── _utils.py          # Utility functions
│   │   └── _views.py          # UI components
│   ├── aika_core/             # Core bot commands
│   │   ├── about.py
│   │   ├── clear_cache.py
│   │   ├── downtime_tracker.py
│   │   ├── eval.py
│   │   ├── fastfetch.py
│   │   ├── help.py
│   │   ├── info.py
│   │   ├── on_off.py
│   │   ├── pingg.py
│   │   ├── source_code.py
│   │   ├── system.py
│   │   ├── terminal.py
│   │   ├── uptime.py
│   │   └── version.py
│   ├── aika_utility_commands/ # Utility commands
│   │   ├── category_info.py
│   │   ├── channel_info.py
│   │   ├── emoji.py
│   │   ├── frame.py
│   │   ├── new_snipe.py
│   │   ├── pfp.py
│   │   ├── role_info.py
│   │   ├── server_info.py
│   │   ├── sticker.py
│   │   ├── thread_info.py
│   │   ├── user_info.py
│   │   └── vc_stats.py
│   ├── binroom_gd_leaderboard/ # Geometry Dash leaderboard
│   │   ├── _cog.py
│   │   ├── _config.py
│   │   ├── _models.py
│   │   ├── _utils.py
│   │   ├── setup.py
│   │   └── views/
│   ├── binroom_infos/         # Server information management
│   │   ├── edit_embed.py
│   │   ├── edit_inforole.py
│   │   ├── force_edit_infoserver.py
│   │   ├── info_channel.py
│   │   ├── info_role.py
│   │   ├── info_server.py
│   │   ├── role_gaming.py
│   │   ├── role_hobi.py
│   │   ├── role_pewarna_nickname.py
│   │   ├── role_ping.py
│   │   ├── role_pulau_asal.py
│   │   ├── role_spesifik_gd.py
│   │   └── rule.py
│   ├── binroom_modules/       # BinRoom-specific modules
│   │   ├── binroom_member_id/ # Membership card generator
│   │   ├── daily_stats.py
│   │   ├── honeypot.py
│   │   ├── invite.py
│   │   ├── log.py
│   │   └── member_streak.py
│   ├── custom_status.py
│   ├── leaderboard_central.py
│   └── moderasi/              # Moderation commands
│       ├── ban.py
│       ├── kick.py
│       ├── lock.py
│       ├── purge.py
│       ├── purge_user.py
│       ├── slowmode.py
│       ├── temp_ban.py
│       ├── timeout.py
│       ├── unban.py
│       ├── unlock.py
│       └── untimeout.py
├── data/                      # Data directory
│   └── aika.db               # SQLite database
├── media/                     # Media assets
├── update_nanti/             # Pending updates
└── changelog.md             # Version history
```

---

## Features

### 1. AI Roleplay Chatbot
Powered by **Groq Qwen 3.8 27B**, Aika can respond to user messages in her persona. She can process both text and image attachments.

**Commands:**
- `ak!ai kuota` - Check real-time Groq API quota
- `ak!ai statistik` - View AI usage statistics
- `ak!ai memory` - Check Aika's memory capacity about you (limited to 75 messages per user)
- `ak!ai memory-reset` - Delete all conversation history with Aika

**Features:**
- Text and image processing
- Reasoning mode (enabled by mentioning @reasoning role)
- Context awareness across channel conversations
- Cooldown system (3s in target channel, 10s when mentioned)
- Token usage optimization

### 2. Honeypot/Trap Channel
Automatically monitors a designated channel and:
- Deletes messages from unauthorized users
- Times out offenders for 28 days
- Logs incidents to admin channel
- Prevents phishing/scam attacks

### 3. Geometry Dash Leaderboard
Tracks and displays BinRoom GD player statistics.

**Commands:**
- `ak!gd-leaderboard` - View leaderboard by category (stars, demons, creator points)
- `ak!gd-leaderboard refresh` - Manually update leaderboard (admin only)
- `ak!gd-leaderboard rebuild` - Re-render from local database (admin only)
- `ak!gd-leaderboard daftarkan <username>` - Register player (admin only)
- `ak!gd-leaderboard hapus-player` - Remove player (admin only)

**Features:**
- Automatic daily updates at midnight WIB
- Categorized rankings (stars, demons, creator points)
- Interactive UI with Discord Components v2
- Profile icon integration

### 4. Membership Card System
Generates printable membership cards for BinRoom members.

**Commands:**
- `ak!membership [@user]` - View membership card
- `ak!membership custom-name <name>` - Set custom name on card
- `ak!membership reset-name` - Reset to Discord display name

**Card Features:**
- Profile picture
- Custom name or Discord display name
- Join date (Indonesian format)
- Member number
- Member type (Owner, Admin, Member)
- User ID
- QR code linking to profile
- Print-ready format (8.56 x 5.4 cm at 300 dpi)

### 5. Moderation Tools
Comprehensive moderation commands.

**Commands:**
- `ak!ban <user> [reason]` - Permanently ban user
- `ak!kick <user> [reason]` - Kick user
- `ak!tempban <user> <duration> [reason]` - Temporary ban
- `ak!unban <user>` - Unban user
- `ak!timeout <user> <duration> [reason]` - Timeout user
- `ak!untimeout <user>` - Remove timeout
- `ak!purge <amount>` - Delete messages
- `ak!purge-user <user> <amount>` - Delete user's messages
- `ak!slowmode <duration>` - Set channel slowmode
- `ak!lock` - Lock channel
- `ak!unlock` - Unlock channel

### 6. Utility Commands
- `ak!ping` - Check bot latency
- `ak!uptime` - View bot uptime and downtime history
- `ak!status` - Check bot status
- `ak!info` - View bot information
- `ak!system` - View system resource usage
- `ak!about` - About Aika
- `ak!help [command]` - Help menu
- `ak!snipe` - View recently deleted messages (up to 5)
- `ak!pfp [@user]` - View profile picture with server/global options
- `ak!banner [@user]` - View banner with server/global options
- `ak!frame [@user]` - View avatar frame/decoration
- `ak!userinfo [@user]` - View detailed user information
- `ak!serverinfo` - View server information
- `ak!roleinfo [@role]` - View role information
- `ak!channelinfo [#channel]` - View channel information
- `ak!categoryinfo [@category]` - View category information
- `ak!threadinfo [@thread]` - View thread information
- `ak!emoji <name>` - View emoji
- `ak!sticker <name>` - View sticker
- `ak!vc-stats` - View voice channel statistics

### 7. Server Information Management
Automated management of information channels and roles.

**Features:**
- Rules display
- Server information
- Role assignment systems (gaming, hobbies, nickname colors, island of origin, GD specific)
- Channel information management

### 8. Logging System
Comprehensive activity logging for administrators.

**Logged Activities:**
- Member joins/leaves/kicks/bans
- Username changes
- Profile picture changes
- Voice channel activity
- Streaming status
- Message deletions
- Role changes
- Reaction additions
- And more...

### 9. Daily Streak System
Tracks member activity streaks.

**Commands:**
- `ak!streak` - View your streak
- `ak!streak leaderboard` - View streak leaderboard
- `ak!streak user [@user]` - View user's streak
- `ak!streak reset [@user]` - Reset streak (admin only)

### 10. Card API
FastAPI/NiceGUI service that generates Discord-style profile cards.

**Endpoint:**
- `GET /api/card.svg` - Returns SVG profile card
- `GET /` - Health check

**Features:**
- Real-time bot data from Discord API
- Fallback images if API fails
- Discord-style card design
- Status indicator
- Custom status display

---

## Installation

### Prerequisites
- Python 3.10 or higher (recommended 3.12+)
- Discord Bot Token
- Groq API Key (for AI features)
- Sightengine API credentials (for content moderation)
- Geometry Dash API credentials (for GD leaderboard)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/AbinDai/Aika-Yokina-BinRoom-Mascot-Discord-Bot.git
   cd Aika-Yokina-BinRoom-Mascot-Discord-Bot
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On Unix/macOS:
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and fill in required values (see Configuration section)

5. **Run the bot**
   ```bash
   python bot.py
   ```

---

## Configuration

### Environment Variables

Edit `.env` file with the following variables:

#### Bot Credentials
```env
TOKEN_BOT=your_discord_bot_token
BINROOM=904972136328888340
CHANNEL_LOGGING=932191307789656064
CHANNEL_SAMBUTAN=904973494813614141
AIKA_CHANNEL_ID=1540785170335006833
CHANNEL_RANJAU=904973494813614141
```

#### AI Configuration
```env
GROQ_API_KEY=your_groq_api_key
```

#### Content Moderation
```env
SIGHTENGINE_USER=your_sightengine_user_id
SIGHTENGINE_SECRET=your_sightengine_secret
```

#### OAuth2 (Optional)
```env
DISCORD_CLIENT_ID=your_client_id
DISCORD_CLIENT_SECRET=your_client_secret
DISCORD_REDIRECT_URL=your_redirect_url
SESSION_SECRET_KEY=your_session_secret
```

#### Geometry Dash Leaderboard
```env
HASH_GJP2_BOT=your_gjp2_hash
BOOMLINGS_SECRET=your_boomlings_secret
```

#### Card API (Optional)
```env
CARD_PORT=16426
ENABLE_CARD_API=true
```

### Configuration File (config.py)

The bot uses Pydantic Settings for type-safe configuration. Key settings include:

- Bot credentials and IDs
- Channel IDs
- Color schemes (embed colors)
- AI settings (cooldowns, limits, token limits)
- Database path
- External links (images, icons)

---

## Architecture

### Bot Structure

The bot follows a modular architecture using Discord.py's Cog system:

1. **Main Entry Point** (`bot.py`)
   - Initializes the bot with intents
   - Loads all cogs automatically
   - Sets up database
   - Manages Card API subprocess
   - Blocks DMs from non-owners

2. **Configuration** (`config.py`)
   - Centralized Pydantic Settings
   - Type-safe environment variable loading
   - Validation and defaults

3. **Database** (`database.py`)
   - SQLite with aiosqlite for async operations
   - Auto-migration from JSON
   - Context manager for connections
   - WAL mode for performance

4. **Cogs** (Modular extensions)
   - Each cog handles a specific feature set
   - Auto-loaded from `cogs/` directory
   - Can be hot-reloaded

### Async Architecture

The bot is fully asynchronous:
- All database operations use aiosqlite
- HTTP requests use aiohttp
- AI API calls are run in thread executors
- No blocking operations in event handlers

### State Management

- Chat memory: In-memory dict with periodic DB saves
- Rate limiting: Token bucket algorithm
- Channel context: Rotating buffer
- Statistics: Session-based tracking

---

## Module Descriptions

### Core Modules

#### `bot.py`
Main bot initialization and lifecycle management.

**Key Functions:**
- `load_cogs()` - Auto-discovers and loads all cogs
- `start_bot()` - Bot startup sequence
- `start_card_api()` - Spawns Card API subprocess
- `on_ready()` - Post-initialization tasks

#### `config.py`
Centralized configuration using Pydantic Settings.

**Classes:**
- `Pengaturan` - Main settings class with validation

**Properties:**
- `jalur_database_terselesaikan` - Resolved database path
- `direktori_utama` - Project root directory
- `jalur_env` - .env file path

#### `database.py`
Database operations and migrations.

**Key Functions:**
- `init_db()` - Schema initialization and migration
- `auto_migrate_from_json()` - JSON to SQLite migration
- `get_connection()` - Async context manager for DB connections

**Tables:**
- `aika_lore` - Character lore
- `user_chats` - AI conversation history
- `gd_players` - Geometry Dash player stats
- `downtime_history` - Bot downtime records
- `daily_stats` - Daily server statistics
- `vc_durations` - Voice channel duration tracking
- `binroom_memberships` - Membership card data
- `streak_member` - Daily streak tracking

#### `card_api.py`
FastAPI/NiceGUI service for SVG card generation.

**Endpoints:**
- `/api/card.svg` - Discord-style profile card
- `/` - Health check

**Features:**
- Real-time Discord API integration
- Base64 image encoding
- Fallback images
- Status color mapping

### AI Chatbot Module (`cogs/aika_chatbot_ai/`)

#### `ai_chatbot.py`
Core AI chatbot logic.

**Class:** `AIPersona`

**Key Methods:**
- `buka_memori_chat()` - Load conversation history from DB
- `simpan_chat()` - Save conversation to DB
- `bikin_respon()` - Generate AI response via Groq API
- `_eksekusi_regenerate()` - Regenerate last response
- `on_message()` - Handle incoming messages

**Features:**
- Multi-modal (text + image)
- Context awareness
- Reasoning mode
- Rate limiting
- Token optimization

#### `commands.py`
AI-related user commands.

**Commands:**
- `ai kuota` - Quota check with progress bars
- `ai statistik` - Usage statistics
- `ai memory` - Memory status
- `ai memory-reset` - Reset memory with confirmation

#### `_persona.py`
Aika's persona definition and system instructions.

**Functions:**
- `infokan_instruksi_sistem()` - Generate system prompt
- `muat_lore_cerita()` - Load character lore

#### `_rate_limiter.py`
API rate limiting to prevent quota exhaustion.

**Class:** `PembatasRate`

**Methods:**
- `cek_batas()` - Check if request is within limits
- `rekam_penggunaan()` - Record token usage

#### `_utils.py`
Utility functions for AI processing.

**Functions:**
- `ekstrak_teksnya_doang()` - Extract text from content
- `hapus_alur_berpikir()` - Remove reasoning tags
- `ilangin_mention()` - Remove mentions
- `masukin_ke_component_v2()` - Format as Components v2
- `proses_gambar()` - Process image attachments
- `sanitasi_matematika()` - Sanitize LaTeX math

#### `_views.py`
UI components for AI interactions.

**Classes:**
- `HapusIngatan` - Memory reset confirmation view
- `buat_ulang_konteks_standalone()` - Regenerate context menu

### Moderation Module (`cogs/moderasi/`)

Individual cog files for each moderation action:
- `ban.py` - Ban users
- `kick.py` - Kick users
- `temp_ban.py` - Temporary bans
- `unban.py` - Unban users
- `timeout.py` - Timeout users
- `untimeout.py` - Remove timeouts
- `purge.py` - Bulk message deletion
- `purge_user.py` - Delete user's messages
- `slowmode.py` - Set slowmode
- `lock.py` - Lock channels
- `unlock.py` - Unlock channels

### Geometry Dash Leaderboard (`cogs/binroom_gd_leaderboard/`)

#### `_cog.py`
Main leaderboard logic.

**Class:** `BinrumLeaderboard`

**Key Methods:**
- `refresh_data_only()` - Fetch player data from API
- `update_tampilan_leaderboard()` - Update leaderboard display
- `render_tampilan_leaderboard_lokal()` - Render from local DB
- `update_otomatis()` - Daily update task (midnight WIB)

**Commands:**
- `gd-leaderboard` - View leaderboard
- `gd-leaderboard refresh` - Manual update
- `gd-leaderboard rebuild` - Re-render locally
- `gd-leaderboard daftarkan` - Register player
- `gd-leaderboard hapus-player` - Remove player

#### `_models.py`
Data models for GD players.

**Class:** `GDPlayer`

#### `_utils.py`
API interaction utilities.

**Functions:**
- `cari_profil_gd()` - Search player profile
- `baca_data_tunggal_player_async()` - Fetch single player stats
- `load_daftar_player_async()` - Load player list from DB
- `simpan_daftar_player_async()` - Save player list to DB
- `buat_embed_gd()` - Create GD-style embed

#### `views/`
UI components for leaderboard:
- `_admin.py` - Admin views
- `_categories.py` - Category selection
- `_registration.py` - Registration UI

### Membership Card (`cogs/binroom_modules/binroom_member_id/`)

#### `cog.py`
Membership card generation.

**Class:** `BinroomID`

**Commands:**
- `membership [@user]` - Generate card
- `membership custom-name <name>` - Set custom name
- `membership reset-name` - Reset name

**Features:**
- Member type detection (Owner, Admin, Member)
- Join order calculation
- Indonesian date formatting
- QR code generation

#### `_card_generator.py`
Card image generation using Pillow.

**Function:** `bikin_kartu_member()`

**Features:**
- Template-based card generation
- Avatar overlay
- Text rendering
- QR code integration
- Print-ready output

### Honeypot (`cogs/binroom_modules/honeypot.py`)

**Class:** `Honeypot`

**Event Handler:** `on_message`

**Actions:**
- Delete messages from trap channel
- Timeout offenders (28 days)
- Log incidents
- Permission error handling

### Core Commands (`cogs/aika_core/`)

Utility and informational commands:
- `about.py` - About Aika
- `clear_cache.py` - Clear bot cache (owner only)
- `downtime_tracker.py` - Track bot downtime
- `eval.py` - Execute Python code (owner only)
- `fastfetch.py` - System information display
- `help.py` - Help menu
- `info.py` - Bot information
- `on_off.py` - Restart/shutdown (owner only)
- `pingg.py` - Latency check
- `source_code.py` - Source code link
- `system.py` - System resource usage
- `terminal.py` - Terminal-like output
- `uptime.py` - Uptime and downtime history
- `version.py` - Version information

### Utility Commands (`cogs/aika_utility_commands/`)

Server and Discord-related utilities:
- `category_info.py` - Category information
- `channel_info.py` - Channel information
- `emoji.py` - Emoji viewer
- `frame.py` - Avatar frame viewer
- `new_snipe.py` - Deleted message viewer
- `pfp.py` - Profile picture viewer
- `role_info.py` - Role information
- `server_info.py` - Server information
- `sticker.py` - Sticker viewer
- `thread_info.py` - Thread information
- `user_info.py` - User information
- `vc_stats.py` - Voice channel statistics

### Server Information (`cogs/binroom_infos/`)

Manages information channels and role assignments:
- `edit_embed.py` - Edit embed messages
- `edit_inforole.py` - Edit info roles
- `force_edit_infoserver.py` - Force edit server info
- `info_channel.py` - Channel information
- `info_role.py` - Role information
- `info_server.py` - Server information
- `role_gaming.py` - Gaming role assignment
- `role_hobi.py` - Hobby role assignment
- `role_pewarna_nickname.py` - Nickname color role
- `role_ping.py` - Ping notification role
- `role_pulau_asal.py` - Island of origin role
- `role_spesifik_gd.py` - GD-specific role
- `rule.py` - Rules display

### Other Modules

- `custom_status.py` - Custom status management
- `leaderboard_central.py` - Centralized leaderboard logic
- `binroom_modules/daily_stats.py` - Daily statistics tracking
- `binroom_modules/invite.py` - Invite tracking
- `binroom_modules/log.py` - Activity logging
- `binroom_modules/member_streak.py` - Streak system

---

## Database Schema

### aika_lore
Stores Aika's character lore and background.

```sql
CREATE TABLE aika_lore (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    original_illustrator TEXT,
    origin_story TEXT,
    contributors TEXT,  -- JSON array
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### user_chats
Stores AI conversation history per user.

```sql
CREATE TABLE user_chats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    role TEXT NOT NULL,  -- 'user', 'assistant', 'system'
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
-- Index on user_id for faster lookups
```

### gd_players
Stores Geometry Dash player statistics.

```sql
CREATE TABLE gd_players (
    account_id_gd INTEGER PRIMARY KEY,
    nama_user_gd TEXT NOT NULL,
    player_id_gd INTEGER DEFAULT 0,
    id_user_discord INTEGER,
    stars INTEGER DEFAULT 0,
    moons INTEGER DEFAULT 0,
    diamonds INTEGER DEFAULT 0,
    secret_coins INTEGER DEFAULT 0,
    user_coins INTEGER DEFAULT 0,
    demons INTEGER DEFAULT 0,
    creator_points INTEGER DEFAULT 0,
    icon INTEGER DEFAULT 0,
    col1 INTEGER DEFAULT 0,
    col2 INTEGER DEFAULT 0,
    glow INTEGER DEFAULT 0,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
-- Indexes on nama_user_gd and id_user_discord
```

### downtime_history
Records bot downtime incidents.

```sql
CREATE TABLE downtime_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    status TEXT NOT NULL,
    timestamp TEXT NOT NULL,
    alasan TEXT NOT NULL
)
```

### daily_stats
Key-value store for daily statistics.

```sql
CREATE TABLE daily_stats (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL  -- Can be JSON string for complex data
)
```

### vc_durations
Tracks voice channel durations.

```sql
CREATE TABLE vc_durations (
    category TEXT NOT NULL,  -- 'status_vc', 'status_live', 'status_vc_kosong'
    target_id INTEGER NOT NULL,
    timestamp TEXT NOT NULL,
    PRIMARY KEY (category, target_id)
)
```

### binroom_memberships
Stores membership card data.

```sql
CREATE TABLE binroom_memberships (
    user_id INTEGER PRIMARY KEY,
    custom_name TEXT,
    join_number INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### streak_member
Tracks daily activity streaks.

```sql
CREATE TABLE streak_member (
    user_id INTEGER PRIMARY KEY,
    streak_skrg INTEGER DEFAULT 0,  -- Current streak
    streak_terlama INTEGER DEFAULT 0,  -- Longest streak
    mulai_skrg TEXT,  -- Current streak start
    terakhir_aktif TEXT,  -- Last activity
    mulai_terlama TEXT,  -- Longest streak start
    selesai_terlama TEXT  -- Longest streak end
)
```

---

## API Integration

### Groq API
Used for AI chatbot functionality.

**Model:** `qwen/qwen3.8-27b`

**Rate Limits:**
- 28 requests/minute
- 950 requests/day
- 7500 tokens/minute
- 190,000 tokens/day

**Features:**
- Text completion
- Image processing (multimodal)
- Reasoning mode
- Low-temperature responses (0.2)

### Geometry Dash API
Used for GD leaderboard.

**Endpoints:**
- Profile search
- Player statistics
- Icon data

**Authentication:**
- GJP2 hash
- Boomlings secret

### Discord API
Core bot functionality.

**Intents:**
- All intents enabled
- Message content
- Members
- Guilds

**Features:**
- Slash commands
- Components v2
- Webhooks
- OAuth2 (optional)

### Sightengine API
Content moderation (currently deprecated in v3.3.0).

**Features:**
- Text moderation
- Image moderation
- NSFW detection

---

## Development Guide

### Adding a New Cog

1. Create a new file in `cogs/` or a subdirectory
2. Define a class inheriting from `commands.Cog`
3. Implement `setup(bot)` function
4. Bot will auto-load on startup

Example:
```python
from discord.ext import commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command()
    async def mycommand(self, ctx):
        await ctx.send("Hello!")

async def setup(bot):
    await bot.add_cog(MyCog(bot))
```

### Database Operations

Use the provided context manager:
```python
async with get_connection() as conn:
    await conn.execute("INSERT INTO table (...) VALUES (...)")
    await conn.commit()
```

### Configuration Access

Access configuration via `config.pengaturan`:
```python
from config import pengaturan

token = pengaturan.token_bot
channel_id = pengaturan.id_channel_aika
color = pengaturan.warna_aika
```

### Error Handling

Most cogs have error handlers:
```python
@commands.command()
async def mycommand(self, ctx):
    # ...

@mycommand.error
async def mycommand_error(self, ctx, error):
    if isinstance(error, commands.MissingPermissions):
        await ctx.send("You don't have permission!", ephemeral=True)
```

### Async Best Practices

- Always use `async/await` for I/O operations
- Use `asyncio.to_thread()` for CPU-bound work
- Avoid blocking operations in event handlers
- Use semaphores for concurrent API calls

### Testing

Manually test commands in Discord before deployment:
1. Start bot locally
2. Join test server
3. Test each command
4. Check error handling
5. Verify database operations

### Code Style

- Follow PEP 8
- Use snake_case for variables and functions
- Use kebab-case for command names
- Add docstrings for functions
- Type hints where appropriate

---

## Troubleshooting

### Bot Won't Start

**Problem:** Bot fails to start with token error

**Solution:**
1. Check `.env` file exists
2. Verify `TOKEN_BOT` is set correctly
3. Ensure token hasn't been revoked
4. Check file permissions

### Database Errors

**Problem:** SQLite database locked or corrupted

**Solution:**
1. Check if `data/` directory exists
2. Verify write permissions
3. Delete corrupted database (data will be lost)
4. Bot will recreate on next startup

### AI Not Responding

**Problem:** AI chatbot doesn't respond

**Solution:**
1. Check `GROQ_API_KEY` is set
2. Verify API key hasn't been revoked
3. Check rate limits with `ak!ai kuota`
4. Ensure channel ID is correct
5. Check bot has message content intent

### Cogs Won't Load

**Problem:** Cog fails to load on startup

**Solution:**
1. Check syntax errors in cog file
2. Verify all imports are correct
3. Check cog follows proper structure
4. Look at console error output

### Card API Not Working

**Problem:** Card SVG not accessible

**Solution:**
1. Check `ENABLE_CARD_API=true` in `.env`
2. Verify port is not in use
3. Check firewall settings
4. Ensure dependencies are installed

### Memory Issues

**Problem:** Bot using too much memory

**Solution:**
1. Reduce AI context window
2. Clear cache with owner command
3. Restart bot periodically
4. Check for memory leaks in custom code

### Rate Limiting

**Problem:** Hitting Discord API rate limits

**Solution:**
1. Add cooldowns to commands
2. Use command buckets
3. Implement retry logic
4. Reduce command frequency

---

## Version History

See [changelog.md](changelog.md) for detailed version history.

### Recent Versions
- **v3.3.1** (Oct 16, 2026) - Bug fixes
- **v3.3.0** (Oct 14, 2026) - Major features and improvements
- **v3.2.1** (Oct 3, 2026) - Bug fixes
- **v3.2.0** - UI improvements and command reorganization
- **v3.1.0** (Oct 1, 2026) - Streak system and utility commands

---

## License

MIT License - See [LICENSE](LICENSE) for details.

## Credits

- **Developer:** Bindai Tsumugi (@arumugi_4405)
- **Character Design:** Collaborative effort by BinRoom members
- **Hosting:** Wispbyte (free tier)

## Support

For issues or questions:
- GitHub Issues: [Repository](https://github.com/AbinDai/Aika-Yokina-BinRoom-Mascot-Discord-Bot)
- Discord Server: BinRoom

---

*Documentation generated for Aika Yokina Bot v3.3.1*
