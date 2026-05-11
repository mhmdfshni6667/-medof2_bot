import os
import asyncio
import uuid
import yt_dlp
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, CallbackQueryHandler, ContextTypes, filters
from concurrent.futures import ThreadPoolExecutor, TimeoutError as FuturesTimeoutError

TOKEN = "8583628312:AAH6o8HYeHmovHRU_mL9U-vkooZ4CpXG49o"
DOWNLOAD_TIMEOUT = 60
executor = ThreadPoolExecutor(max_workers=1)

CHANNELS = ["@mhmedwwww"]  # غيرها

async def is_subscribed(bot, user_id):
    for ch in CHANNELS:
        try:
            member = await bot.get_chat_member(ch, user_id)
            if member.status in ["left", "kicked"]:
                return False
        except:
            return False
    return True

def sub_keyboard():
    return InlineKeyboardMarkup([[
        InlineKeyboardButton("📢 اشترك بالقناة", url=f"https://t.me/{CHANNELS[0].replace('@','')}"),
        InlineKeyboardButton("✅ تحقق", callback_data="check_sub")
    ]])

def download_sync(url, mode):
    """تحميل الفيديو/الصوت مع اسم ملف عشوائي"""
    # اسم ملف فريد لتجنب التصادم مع أي مجلد
    unique_id = str(uuid.uuid4())[:8]
    filename = f"download_{unique_id}.%(ext)s"
    
    opts = {
        "outtmpl": filename,
        "quiet": True,
        "no_warnings": True,
        "format": "mp4/best" if mode == "video" else "bestaudio",
        "postprocessors": [{"key": "FFmpegExtractAudio", "preferredcodec": "mp3"}] if mode == "audio" else [],
    }
    
    try:
        with yt_dlp.YoutubeDL(opts) as ydl:
            ydl.download([url])
        
        # البحث عن الملف الذي يبدأ بالاسم الفريد
        for f in os.listdir():
            if f.startswith(f"download_{unique_id}"):
                # تأكد أنه ملف وليس مجلد
                if os.path.isfile(f):
                    return f
                else:
                    # إذا كان مجلداً (مستحيل تقريباً لكن احتياطاً)
                    continue
        return None
    except Exception as e:
        print(f"Download error: {e}")
        return None

async def download_video(url, mode):
    loop = asyncio.get_event_loop()
    try:
        future = loop.run_in_executor(executor, download_sync, url, mode)
        file = await asyncio.wait_for(future, timeout=DOWNLOAD_TIMEOUT)
        return file
    except asyncio.TimeoutError:
        return "TIMEOUT"
    except Exception as e:
        print(f"Async error: {e}")
        return None

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not await is_subscribed(context.bot, user_id):
        await update.message.reply_text("🚫 اشترك أولاً:", reply_markup=sub_keyboard())
        return
    await update.message.reply_text("📎 أرسل رابط الفيديو")

async def check_sub(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    if await is_subscribed(context.bot, q.from_user.id):
        await q.edit_message_text("✅ تم التحقق يمكنك الاستخدام")
    else:
        await q.edit_message_text("🚫 لم تشترك بعد", reply_markup=sub_keyboard())

async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not await is_subscribed(context.bot, user_id):
        await update.message.reply_text("🚫 لازم تشترك أولاً:", reply_markup=sub_keyboard())
        return
    url = update.message.text.strip()
    if not url.startswith("http"):
        await update.message.reply_text("📎 أرسل رابط صحيح فقط")
        return
    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton("📹 فيديو", callback_data=f"video|{url}")],
        [InlineKeyboardButton("🎧 صوت", callback_data=f"audio|{url}")]
    ])
    await update.message.reply_text("اختر النوع:", reply_markup=keyboard)

async def buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    mode, url = q.data.split("|", 1)
    await q.edit_message_text("⏬ جاري التحميل... (قد يستغرق دقيقة)")
    
    try:
        file = await download_video(url, mode)
        if file == "TIMEOUT":
            await q.message.reply_text(f"❌ استغرق التحميل أكثر من {DOWNLOAD_TIMEOUT} ثانية. حاول برابط آخر.")
            return
        elif file and os.path.isfile(file):
            with open(file, "rb") as f:
                if mode == "audio":
                    await q.message.reply_audio(audio=f, read_timeout=120, write_timeout=120)
                else:
                    await q.message.reply_video(video=f, read_timeout=120, write_timeout=120)
            os.remove(file)
            await q.message.reply_text("✅ تم التحميل والإرسال بنجاح!")
        else:
            await q.message.reply_text("❌ فشل التحميل. تأكد من الرابط وحاول مجدداً.")
    except Exception as e:
        await q.message.reply_text(f"❌ خطأ: {str(e)[:100]}")

app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CallbackQueryHandler(check_sub, pattern="check_sub"))
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle))
app.add_handler(CallbackQueryHandler(buttons))

print("✅ Bot running...")
app.run_polling()
