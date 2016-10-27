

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