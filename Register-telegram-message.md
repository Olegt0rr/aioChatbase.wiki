Example of usage with [aiogram](https://github.com/aiogram/aiogram) Telegram library
``` python
import asyncio

from aiochatbase import Chatbase
from aiogram import Bot, types
from aiogram.dispatcher import Dispatcher
from aiogram.utils.executor import start_polling

TELEGRAM_TOKEN = 'BOT TOKEN HERE'
CHATBASE_TOKEN = 'CB TOKEN HERE'

loop = asyncio.get_event_loop()
bot = Bot(token=TELEGRAM_TOKEN, loop=loop)
dp = Dispatcher(bot)
cb = Chatbase(CHATBASE_TOKEN, platform='Telegram', loop=loop, task_mode=True)

@dp.message_handler(commands=['start'])
async def receive_start(message: types.Message):
    user = message.from_user
    await cb.register_message(user_id=user.id, intent='help command')
    await message.reply("Powered by aiogram.")

if __name__ == '__main__':
    start_polling(dp, loop=loop, skip_updates=True)
```