1) Import Chatbase
```python
from aiochatbase import Chatbase
```

2) Create cb instance
```python
cb = Chatbase(API_KEY, BOT_PLATFORM)
```

3) Register handled message
```python
await cb.register_message(user_id='123456', intent='start')
```

4) Register non-handled message
```python
await cb.register_message(user_id='123456', intent='unknown message', not_handled=True)
```

5) Register url click
```python
await cb.register_click(url='google.com')
```

6) Close instance on your app shutdown
```python
await cb.close()
```