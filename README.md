import logging
import matplotlib.pyplot as plt
from telegram import (
    Update,
    ReplyKeyboardMarkup,
    InlineKeyboardMarkup,
    InlineKeyboardButton
)
from telegram.ext import (
    ApplicationBuilder,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters
)

# ======================
# 🔐 ВСТАВЬ СВОЙ TOKEN
# ======================
TELEGRAM_TOKEN = "ВСТАВЬ_СЮДА_TOKEN_ОТ_BOTFATHER"

# ======================
logging.basicConfig(level=logging.INFO)

# ======================
# КНОПКИ
# ======================
MAIN_KEYBOARD = ReplyKeyboardMarkup(
    [
        ["▶ START", "⏸ STOP"],
        ["📊 REPORT", "📉 EQUITY"],
        ["📱 DASHBOARD"]
    ],
    resize_keyboard=True
)

# ======================
# ФЕЙКОВАЯ EQUITY (пока)
# ======================
equity = [1, 1.02, 1.01, 1.05, 1.12]

def build_equity_chart():
    plt.plot(equity)
    plt.title("Equity Curve")
    plt.savefig("equity.png")
    plt.close()

# ======================
# HANDLERS
# ======================
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "🤖 AI Trader запущен.\nВыбирай действие:",
        reply_markup=MAIN_KEYBOARD
    )

async def text_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text

    if text == "▶ START":
        await update.message.reply_text("🚀 Автономный режим ВКЛ")

    elif text == "⏸ STOP":
        await update.message.reply_text("🛑 Автономный режим ОСТАНОВЛЕН")

    elif text == "📊 REPORT":
        await update.message.reply_text(
            "📊 REPORT\n"
            "Trades: 12\n"
            "Winrate: 58%\n"
            "Drawdown: -3.2%"
        )

    elif text == "📉 EQUITY":
        build_equity_chart()
        await update.message.reply_photo(photo=open("equity.png", "rb"))

    elif text == "📱 DASHBOARD":
        keyboard = InlineKeyboardMarkup([[
            InlineKeyboardButton(
                "OPEN AI TRADER APP",
                web_app={"url": "https://telegram_ai_trader.net"}
            )
        ]])
        await update.message.reply_text(
            "📱 Открыть Dashboard:",
            reply_markup=keyboard
        )

# ======================
# START
# ======================
def main():
    app = ApplicationBuilder().token(TELEGRAM_TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT, text_handler))

    print("🤖 Telegram AI Trader запущен")
    app.run_polling()

if __name__ == "__main__":
    main()
