
## 参考
[Python 標準ロギングモジュール logging の使い方メモ](http://www.sakito.com/2012/10/python-logging.html)


### レベル
```
レベル 関数  数値  概要
CRITICAL    logging.critical()  50  停止してしまうような致命的な問題用
ERROR   logging.error() 40  重大な問題用
WARNING logging.warning()   30  実行機能で問題が発生した場合用
INFO    logging.info()  20  動作情報表示用
DEBUG   logging.debug() 10  詳細な情報表示用
NOTSET      0   全てを出力。基本的に設定用の値
```

### フォーマット 
```
フォーマット  概要
%(asctime)s 実行時刻
%(filename)s    ファイル名
%(funcName)s    関数名
%(levelname)s   DEBUG、INFO等のレベル名
%(lineno)d  行番号
%(name)s    呼びだしたログの定義名
%(module)s  モジュール名
%(message)s ログメッセージ
%(process)d プロセスID
%(thread)d  スレッドID
```

### 使い方
```python
import logging
import logging.config
import traceback

logging.config.fileConfig(fname='logging.conf')
logger = logging.getLogger('app')

# test
for i in range(10000):
    logger.error("Raise Error!") # 40  重大な問題用
    logger.warning("Warning..") #  30  実行機能で問題が発生した場合用
    logger.info("Hello Logger :D") # 20  動作情報表示用
    logger.debug("Hello Logger is run...") # 10  詳細な情報表示用
```

### config

logging.conf

```config
[loggers]
keys=root, app

[handlers]
keys=consoleHandler, fileHandler

[formatters]
keys=logFormatter

[logger_root]
level=DEBUG
handlers=consoleHandler, fileHandler

[logger_app]
level=DEBUG
handlers=consoleHandler, fileHandler
qualname=app
propagate=0

[handler_consoleHandler]
class=StreamHandler
level=DEBUG
formatter=logFormatter
args=(sys.stdout,)

[handler_fileHandler]
class=handlers.RotatingFileHandler
level=DEBUG
formatter=logFormatter
args=('app.log', 'wb', (5*1024*1024), 3) # 5MB

[formatter_logFormatter]
format = [%(asctime)s],%(name)-5s, %(levelname)-8s,%(filename)-20s,%(lineno)-4d,%(module)-15s,%(funcName)-15s,%(message)s


```