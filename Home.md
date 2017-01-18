Welcome to the pyside_cookbook wiki!
逆引きPySide

### PySide Documentation
http://pyside.github.io/docs/pyside/


### Verision

- PySide 1.2.4 : python=2.6, 2.7, 3.2, 3.3, 3.4




# PyQt ? PySide ? どっちを使う?
現在2017/1/18

結論=PyQt

## 経緯
一年ほど前からPySideを使ってアプリを使っている．

PySideの最新は1.2.1でPython=3.3しか使えない．
PySideを中心にGUI開発をしていると，古いPythonしか使えず，周辺モジュールとの関係で不都合が生じる．

```
> conda search pyside
pyside
                             1.1.2                    py27_0  defaults
                             1.1.2                    py33_0  defaults
                             1.2.0                    py27_0  defaults
                             1.2.0                    py33_0  defaults
                             1.2.1                    py27_0  defaults
                          *  1.2.1                    py33_0  defaults
```

1. 例えば PyQtGraph

python34からしか使えない．むしろpython3.5に対応している．

```
> conda search pyqtgraph
pyqtgraph                    0.9.10                   py27_0  defaults
                             0.9.10                   py34_0  defaults
                             0.9.10                   py35_0  defaults
                             0.9.10                   py27_1  defaults
                             0.9.10                   py34_1  defaults
                             0.9.10                   py35_1  defaults
```

なのでPySide => PyQt5に移行します．

# PySideとPyQtの差異

インポート
```
from PyQt4.QtCore import *
import PyQt4.QtCore
と書く代わりに、次のように書いてください。
from PySide.QtCore import *
import PySide.QtCore
```

シグナル
```
# Define a new signal called 'trigger' that has no arguments.
#trigger = QtCore.pyqtSignal()
#PSEP 100 [pyside.org]でも述べられているように、
#PySideでは、QtCore.Signal() and QtCore.Slot() を代わりに使います。.
#もしPyQt用のコードをPySideの命名規則に従うよう変更したいなら、簡単な定義をすればよいです。
# PySide , PyQt
QtCore.Signal = QtCore.pyqtSignal
QtCore.Slot = QtCore.pyqtSlot
```

ツール
```
PyQt : PySide
pyuic4 -> pyside-uic
pyrcc4 -> pyside-rcc4
pylupdate4 -> pyside-lupdate
```

コンストラクタ
```
#クラスを継承したとき、必ず親クラスのコンストラクタを呼ばなくてはなりません
#PyQtでは次のようなコードが許容されています。
class Window(QtGui.QWidget):
    def __init__(self, parent=None):
        super(QtGui.QWidget, self).__init__(parent)
        [...]
#このコードでは、直接の親クラス（QtGui.QWidget）のコードは呼ばれません。
#PySide では 正しいコードを書く事が求められます。
class Window(QtGui.QWidget):
    def __init__(self, parent=None):
        super(Window, self).__init__(parent)
        [...]
```
