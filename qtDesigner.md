[contents]

## エラー対策
pyside-uicを実行するとコマンドがないとエラー．

原因/解決方法

原因はcondaを使ってpysideをインストールしたために発生している．conda uninstallで削除して後．pipを使って入れなおすと解消．

```bash
conda uninstall pyside

pip install pyside
```

## Qt Designer を使った画面の作成と表示

PySide をインストールすると、一緒に Qt Designer も入っています。 場所はちょっとわかりづらいですがPython のインストール場所\Lib\site-packages\PySide内にdesigner.exeがあります。 英語ですが、特に問題なく使用できます。


### ui ファイルを直接読み込む場合
```python

import os
import sys
from PySide import QtGui, QtUiTools
if __name__ == "__main__":
    app = QtGui.QApplication(sys.argv)
    # Ui Loader
    loader = QtUiTools.QUiLoader()
    # Ui ファイルを読み込んでオブジェクトを取得
    ui = loader.load(os.path.dirname(os.path.abspath(sys.argv[0])) + "/Ui.ui")
    # 表示
    ui.show()
    # 各ウィジェットなどは、デザイナーで設定した名前でアクセスできる
    ui.exit_action.triggered.connect(app.quit)
    sys.exit(app.exec_())
```


### .uiファイルを.pyファイルに変換して使う

pyside-uic.exe Ui_.ui > Ui_.py

#### 継承
```python

from PySide.QtCore import *
from PySide.QtGui import *

from Ui_ import Ui_MainWindow

class MainWindow(QMainWindow, Ui_MainWindow):

    def __init__(self, parent=None):
        super(MainWindow, self).__init__(parent) # python2.x
        self.setupUi(self)

if __name__ == "__main__":
    app = QApplication([])
    w = MainWindow()
    w.show()
    sys.exit(app.exec_())

```

### インスタンス化
```python

from PySide.QtCore import *
from PySide.QtGui import *

from Ui_Dialog import Ui_Dialog

class SimpleDialog(QDialog):
  def __init__(self, parent=None):
    super().__init__(parent) #python3.x
    self.ui = Ui_Dialog()
    self.ui.setupUi(self)

  @slot()
  def change_input(self, qstring):
    

if __name__ == '__main__':
  app = QApplication(sys.argv)
  dialog = SimpleDialog()
  dialog.show()
  app.exec_(sys.exit())

```

## リソースファイルを使う方法
http://log.noiretaya.com/259 http://flame-blaze.net/archives/3041

```bash
パスを通す
PATH C:Anaconda2_32bit\Lib\site-packages\PySide\
変換
pyside-rcc -py2  Resource.qrc > Resource_rc.py
```

```
インポート
import PC_Momentum_Logger.Resource_rc
```
```
Resource_rc
<RCC>
   <qresource prefix="/" >
       <file>jquery.min.js</file>
       <file>overwrite.css</file>
   </qresource>
</RCC>
```

