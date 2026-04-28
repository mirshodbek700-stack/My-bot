# My-bot
aiogram
import sqlite3
import asyncio
from aiogram import Bot, Dispatcher, types, F
from aiogram.types import ReplyKeyboardMarkup, KeyboardButton
from aiogram.filters import CommandStart

# --- SOZLAMALAR ---
TOKEN = "SIZNING_BOT_TOKENINGIZ"
PREZENTATSIYA_NARXI = 2500
REFERAL_BONUS = 1000
KARTA_RAQAM = "8600000000000000"  # O'zingiznikini yozing
KARTA_EGASI = "ISMINGIZ"

bot = Bot(token=TOKEN)
dp = Dispatcher()

# --- DATABASE SOZLASH ---
def init_db():
    conn = sqlite3.connect("users.db")
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS users 
                      (user_id INTEGER PRIMARY KEY, balance INTEGER DEFAULT 0, 
                      is_first_free INTEGER DEFAULT 1)''')
    conn.commit()
    conn.close()

# --- TUGMALAR ---
menu = ReplyKeyboardMarkup(
    keyboard=[
        [KeyboardButton(text="⏳ Prezentatsiya (2500 so'm)"), KeyboardButton(text="💰 Balansim")],
        [KeyboardButton(text="🎁 Do'stlarni taklif qilish"), KeyboardButton(text="💳 To'ldirish")]
    ],
    resize_keyboard=True
)

@dp.message(CommandStart())
async def start(message: types.Message):
    user_id = message.from_user.id
    ref_id = message.text.split()[1] if len(message.text.split()) > 1 else None
    
    conn = sqlite3.connect("users.db")
    cursor = conn.cursor()
    cursor.execute("SELECT user_id FROM users WHERE user_id = ?", (user_id,))
    user = cursor.fetchone()

    if not user:
        cursor.execute("INSERT INTO users (user_id) VALUES (?)", (user_id,))
        if ref_id and ref_id.isdigit() and int(ref_id) != user_id:
            cursor.execute("UPDATE users SET balance = balance + ? WHERE user_id = ?", (REFERAL_BONUS, int(ref_id)))
            try:
                await bot.send_message(ref_id, f"🎁 Do'stingiz qo'shildi! Balansingizga {REFERAL_BONUS} so'm qo'shildi.")
            except: pass
        conn.commit()
    conn.close()
    await message.answer("Xush kelibsiz! Kerakli bo'limni tanlang:", reply_markup=menu)

@dp.message(F.text == "💰 Balansim")
async def check_balance(message: types.Message):
    conn = sqlite3.connect("users.db")
    cursor = conn.cursor()
    cursor.execute("SELECT balance, is_first_free FROM users WHERE user_id = ?", (message.from_user.id,))
    res = cursor.fetchone()
    conn.close()
    status = "✅ 1 ta bepul bor" if res[1] == 1 else "❌ Bepul imkoniyat ishlatilgan"
    await message.answer(f"Balansingiz: {res[0]} so'm\nHolat: {status}")

@dp.message(F.text == "💳 To'ldirish")
async def refill(message: types.Message):
    await message.answer(f"Hisobni to'ldirish uchun pul o'tkazing:\n\n💳 `{KARTA_RAQAM}`\n👤 {KARTA_EGASI}\n\nChekni adminga yuboring.")

@dp.message(F.text == "🎁 Do'stlarni taklif qilish")
async def invite(message: types.Message):
    bot_info = await bot.get_me()
    link = f"https://t.me/{bot_info.username}?start={message.from_user.id}"
    await message.answer(f"Do'stingiz uchun {REFERAL_BONUS} so'm olasiz!\nSizning havolangiz:\n{link}")

@dp.message(F.text == "⏳ Prezentatsiya (2500 so'm)")
async def order(message: types.Message):
    user_id = message.from_user.id
    conn = sqlite3.connect("users.db")
    cursor = conn.cursor()
    cursor.execute("SELECT balance, is_first_free FROM users WHERE user_id = ?", (user_id,))
    res = cursor.fetchone()

    if res[1] == 1:
        cursor.execute("UPDATE users SET is_first_free = 0 WHERE user_id = ?", (user_id,))
        await message.answer("Birinchi prezentatsiya bepul! Mavzuni yozing.")
    elif res[0] >= PREZENTATSIYA_NARXI:
        cursor.execute("UPDATE users SET balance = balance - ? WHERE user_id = ?", (PREZENTATSIYA_NARXI, user_id))
        await message.answer(f"Hisobingizdan {PREZENTATSIYA_NARXI} so'm yechildi. Mavzuni yozing.")
    else:
        await message.answer("Balans yetarli emas.")
    conn.commit()
    conn.close()

async def main():
    init_db()
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
users.db
__pycache__/
.replit
