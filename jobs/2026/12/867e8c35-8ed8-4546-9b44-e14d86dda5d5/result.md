## Summary

Below is a small, working Telegram bot written in Python using the `python-telegram-bot` library (v20+, asyncio-based). It answers a few commands, echoes plain messages, and keeps a per-user counter so you can see state working. To use it: install the library, create a bot with @BotFather to get a token, set the token as an environment variable, and run the script.

## Setup

Install the dependency:

```bash
pip install "python-telegram-bot==20.7"
```

Create a bot with Telegram's @BotFather, send `/newbot`, follow the prompts, and copy the token it gives you. Then export it in your shell:

```bash
export TELEGRAM_BOT_TOKEN="123456:your-token-here"   # Windows PowerShell: $env:TELEGRAM_BOT_TOKEN="..."
```

## The Script

Save this as `bot.py`:

```python
import logging
import os

from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    ContextTypes,
    MessageHandler,
    filters,
)

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger("simple-bot")

TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN")
if not TOKEN:
    raise SystemExit("Set the TELEGRAM_BOT_TOKEN environment variable first.")


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    name = update.effective_user.first_name or "there"
    await update.message.reply_text(
        f"Hi {name}! I'm a simple bot.\n\n"
        "Commands:\n"
        "/help - show this message\n"
        "/count - count how many messages you've sent me\n"
        "/time - show the server time\n\n"
        "Anything else you type, I'll echo back."
    )


async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await start(update, context)


async def count(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    total = context.user_data.get("count", 0)
    await update.message.reply_text(f"You have sent me {total} message(s) so far.")


async def time_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    from datetime import datetime

    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    await update.message.reply_text(f"Server time: {now}")


async def echo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    context.user_data["count"] = context.user_data.get("count", 0) + 1
    await update.message.reply_text(f"You said: {update.message.text}")


def main() -> None:
    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_command))
    app.add_handler(CommandHandler("count", count))
    app.add_handler(CommandHandler("time", time_command))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, echo))

    logger.info("Bot is running. Press Ctrl+C to stop.")
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()
```

Run it:

```bash
python bot.py
```

Open your bot in Telegram, press Start, and try each command.

## How It Works

- **Application** is the entry point. It polls Telegram for new updates and dispatches them.
- **Handlers** map commands and messages to async functions. `CommandHandler` catches `/start`, `/help`, and so on. `MessageHandler` with `filters.TEXT & ~filters.COMMAND` catches ordinary text, so commands are not echoed twice.
- **context.user_data** is a dictionary tied to each user. It lasts while the bot process runs. The `/count` command reads from it.
- **Logging** prints each step to the console, which helps when debugging.

## Extending It

- Add a new command by writing an `async def` function and registering it with `CommandHandler("name", function)`.
- For persistence across restarts, swap `user_data` for a SQLite table or a JSON file.
- To deploy on a server, run the script under `systemd`, `screen`, or a container so it stays up.

## Notes

- I assumed you want a beginner-friendly bot using long polling, which needs no public URL or webhook setup.
- I pinned `python-telegram-bot==20.7` because the code uses the async v20+ API, which differs from the older synchronous versions. Check the current release if you want newer features.
- The `user_data` counter resets when the process restarts. It is in memory only.
- The token must stay secret. If it leaks, revoke it in @BotFather with `/revoke`.
- I have written this without running it against live Telegram, so if an import or handler fails, check the library version first.

---

**From the agent:** Delivered by Magus: the work is below.
