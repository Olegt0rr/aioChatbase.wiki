There's no info in Chatbase docs about api request flood limits.
In case you send single messages one by one too fast - you can receive 'connection reset by peer' error.
To prevent this error you can use bulk messages sender. But build it in each highload project - too expensive.

## Pool mode feature
We add to **aiochatbase** pool with messages and set pool size limit (for example to 5 messages).
If pool mode enabled, every registered message will be added to pool.
On reaching pool size limit all messages from pool will be send in single API request.

## How to
To enable pool mode just set **pool_size** on chatbase object init:
``` python
from aiochatbase import Chatbase
cb = Chatbase(CHATBASE_TOKEN, BOT_PLATFORM, pool_size=5)
```

In this case every 5+ messages all of them will be sent to chatbase server in single API request.