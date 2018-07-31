In order not to block the execution of your code while saving statistics, we added **the task mode** to the library. 

When you call `await cb.register_message(...)` the library creates a background task and immediately resume to your code execution.

***

To use task mode, just add `task_mode=True` to cb initiation:
```python
from aiochatbase import Chatbase
cb = Chatbase(api_key=API_KEY, platform=PLATFORM, task_mode=True)
```


***

Full example of using **task_mode** is [here](https://github.com/Olegt0rr/aioChatbase/blob/master/examples/task_feature.py)!