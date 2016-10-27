

```python


class RenamerDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        # self.setWindowFlags(Qt.WindowStaysOnTopHint) <- (注意) 最前面表示をしていると，親オブジェクトからの呼び出し時にエラー
        self.setWindowTitle("Rename")
        self.resize(400, 100)

        self.setUpUi()

    def setUpUi(self):
        self.verticallayout = QVBoxLayout(self)

        self.formLayout = QFormLayout()

        # Row 0
        self.label_orign = QLabel('origin name', self)
        self.formLayout.setWidget(0, QFormLayout.LabelRole, self.label_orign)

        self.stxt_orign = QLabel('default_name.txt', self)
        self.formLayout.setWidget(0, QFormLayout.FieldRole, self.stxt_orign)

        # Row 1
        self.label_newname = QLabel('Your Name', self)
        self.formLayout.setWidget(1, QFormLayout.LabelRole, self.label_newname)

        self.edit_newname = QLineEdit("Please Your Name", self)
        self.formLayout.setWidget(1, QFormLayout.FieldRole, self.edit_newname)

        # Add Layout
        self.verticallayout.addLayout(self.formLayout)

        # Button Box
        self.buttonBox = QDialogButtonBox(self)
        self.buttonBox.setOrientation(Qt.Horizontal)
        self.buttonBox.setStandardButtons(QDialogButtonBox.Ok | QDialogButtonBox.Cancel)
        self.verticallayout.addWidget(self.buttonBox)

        self.buttonBox.accepted.connect(self.accept)
        self.buttonBox.rejected.connect(self.reject)


    def get_newname(self):
        return self.edit_newname.text()

    @staticmethod #<- (注意) ここが味噌
    def getNewName(parent=None):
        dialog = RenamerDialog(parent)
        result = dialog.exec_()
        newname = dialog.get_newname()
        return (newname, result == QDialog.Accepted)

class MyWindow(QWidget):
    def __init__(self):
        QWidget.__init__(self)

    def open_modal(self, pre_txt_path):

        newname, ok = RenameTools.RenamerDialog.getNewName(parent=self)
        print("newname:{}, ok:{}".format(newname, ok))


```