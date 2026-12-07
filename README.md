import os
from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters
)

TOKEN = os.getenv("BOT_TOKEN")
contest = None

async def admin(update, context):
    user = update.effective_user
    chat = update.effective_chat
    member = await context.bot.get_chat_member(chat.id, user.id)
    return member.status in ("administrator", "creator")

async def start(update, context):
    await update.message.reply_text(
        "🎰 أهلاً بك في بوت مسابقة 777"
    )

async def startcontest(update, context):
    global contest

    if not await admin(update, context):
        return

    if not update.message.reply_to_message:
        await update.message.reply_text(
            "استخدم الأمر كرد على منشور المسابقة."
        )
        return

    contest = {
        "chat": update.effective_chat.id,
        "post": update.message.reply_to_message.message_id
    }

    await update.message.reply_text(
        "🎰 بدأت المسابقة! أول من يحصل على 777 يفوز 🏆"
    )

async def dice(update, context):
    global contest

    msg = update.message

    if not contest or not msg.dice:
        return

    if msg.dice.emoji != "🎰":
        return

    if msg.chat_id != contest["chat"]:
        return

    if not msg.reply_to_message:
        return

    if msg.reply_to_message.message_id != contest["post"]:
        return

    if msg.dice.value == 64:
        winner = msg.from_user.mention_html()

        await msg.reply_text(
            f"🏆 مبروك! {winner}\n"
            "أنت الفائز بمسابقة 777 🎰",
            parse_mode="HTML"
        )

        contest = None

async def endcontest(update, context):
    global contest

    if await admin(update, context):
        contest = None
        await update.message.reply_text("🛑 انتهت المسابقة.")

app = Application.builder().token(TOKEN).build()

app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("startcontest", startcontest))
app.add_handler(CommandHandler("endcontest", endcontest))
app.add_handler(MessageHandler(filters.Dice.ALL, dice))

app.run_polling()# Dala777_Slots_bot
Pnblic
