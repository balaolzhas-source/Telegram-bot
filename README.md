# Telegram-bot
from aiogram import Bot, Dispatcher, types import asyncio  bot = Bot(token="МҰНДА_ТОКЕН") dp = Dispatcher()  @dp.message() async def auto_reply(msg: types.Message):     if not msg.text:         return      text = msg.text.lower()      if "привет" in text:         await msg.reply("Привет 🙂 а ты?")  async def main():    await dp.start_polling(bot)  
