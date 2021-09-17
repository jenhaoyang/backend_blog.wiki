```
policy = asyncio.get_event_loop_policy()
policy.set_event_loop(policy.new_event_loop())
loop = asyncio.get_event_loop()
```

參考:  
https://stackoverflow.com/a/29705642  