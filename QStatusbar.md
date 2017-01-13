
# 基本
```python
class window(QMainWindow):
    self.statusbar = QStatusBar()
    self.setStatusBar(self.statusbar)
    self.statusbar.clearMessage ()
    self.statusbar.showMessage (text, timeout=0)
```