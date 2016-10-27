
## 基本
```python
class MyDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        
        self.edit_ExpName = QLineEdit("BAN20161021", self)
        self.edit_ExpName.setObjectName("edit_Expname")
        self.edit_ExpId = QLineEdit('100', self)
        self.edit_ExpId.setObjectName("edit_ExpId")

        # Connect Signal and Slot
        self.editors = (self.edit_ExpName, self.edit_ExpId)
        for editor in self.editors:
            editor.textEdited.connect(self.change_text)
        
        self.mySettings = QSettings("setting.ini", QSettings.IniFormat)
        self.readSettings()

    def writeSettings(self):
        for editor in self.editors:
            self.mySettings.setValue(editor.objectName(), editor.text())

    def readSettings(self):
        for editor in self.editors:
            t = self.mySettings.value(editor.objectName())
            editor.setText(t)
```

## 画面サイズの保存
```python
画面サイズの保存 †
def __init__():
        # 設定を読み込む
       self.mySettings = QSettings("my company", "hoge Analyser") # レジストリ
      self.mySettings = QSettings("myMDIApp.ini", QSettings.IniFormat) # iniファイル
       self.restoreGeometry(self.mySettings.value("abc/geometry")) # QWidgetとQMainWIndow
       self.restoreState(self.mySettings.value("abc/windowState")) # QMainWindow
# ウインドウを閉じた時
def closeEvent(self, event):
       self.mySettings.setValue("abc/geometry", self.saveGeometry())
       self.mySettings.setValue("abc/windowState", self.saveState())
       # 終了処理
       qApp.quit()
```