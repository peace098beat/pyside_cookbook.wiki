
# PyQt5インストール Windows

anacondaをインストールすればはじめから入っている。

終わり。

```python
# -*- coding: utf-8 -*-

import sys
from PyQt5.QtWidgets import QApplication, QWidget, QPushButton

if __name__ == '__main__':
    app = QApplication(sys.argv)
    
    window = QWidget()
    button = QPushButton('button A', window) # ボタンを埋め込み
    window.show()

    sys.exit(app.exec_())
```