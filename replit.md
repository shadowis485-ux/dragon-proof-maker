# Proof Generator Discord Bot

A Discord bot that generates fake proof screenshots for platforms like Bloxfruit, Discord Nitro, CashApp, PayPal, Robux, and Minecraft. Built with Python, discord.py, and Playwright (headless Chromium).

## How to run

The workflow **Start application** runs `python main.py`. Start or restart it from the Replit interface.

## Configuration

- **`config.py`** — holds `TOKEN`, `GUILD_ID`, `CHANNELS`, `OWNER_IDS`, and `BOT_ID`.
- The bot token can be overridden by setting a `DISCORD_TOKEN` environment secret (takes precedence over `config.TOKEN`).

## Dependencies

- `discord.py >= 2.3.0`
- `playwright >= 1.40.0` + Chromium (installed via `python -m playwright install chromium`)
- `pytz`

## User preferences

_None recorded yet._
