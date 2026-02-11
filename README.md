from telegram import Update
from telegram.ext import (
    ApplicationBuilder,
    CommandHandler,
    ContextTypes
)
from config import BOT_TOKEN

# In-memory user store (TEMPORARY)
# Later this becomes a database
USERS = {}

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user

    # Register user if new
    if user.id not in USERS:
        USERS[user.id] = {
            "username": user.username,
            "wallet": None,
            "active_trade": None
        }

    await update.message.reply_text(
        f"👋 Welcome {user.first_name}\n\n"
        "This is a Solana trading bot.\n\n"
        "Available commands:\n"
        "/create_wallet – Create new wallet\n"
        "/import_wallet – Import existing wallet\n"
        "/balance – View wallet balance\n"
        "/buy – Buy token\n"
        "/status – Trade status\n"
        "/help – Show help"
    )

async def help_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "📖 Help\n\n"
        "This bot allows you to:\n"
        "- Create or import a Solana wallet\n"
        "- Buy tokens using token CA\n"
        "- Auto-sell at profit target\n\n"
        "Start with /create_wallet or /import_wallet"
    )

def main():
    if not BOT_TOKEN:
        raise ValueError("BOT_TOKEN not set")

    app = ApplicationBuilder().token(BOT_TOKEN).build()

    # Command handlers
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_cmd))

    print("🤖 Bot is running...")
    app.run_polling()

if __name__ == "__main__":
    main()
