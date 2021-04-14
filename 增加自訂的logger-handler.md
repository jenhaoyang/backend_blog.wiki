manual configuration of all logging you currently have to listen to the setup_logging signal:
```
    import celery.signals

    @celery.signals.setup_logging.connect
    def on_celery_setup_logging(**kwargs):
        pass
```

參考：  
https://github.com/celery/celery/issues/3428#issuecomment-245058020  