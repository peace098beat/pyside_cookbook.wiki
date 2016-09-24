[PySide:QLineEdit](https://srinikom.github.io/pyside-docs/PySide/QtGui/QLineEdit.html#PySide.QtGui.PySide.QtGui.QLineEdit.textChanged)

[PySide:QLabel](https://srinikom.github.io/pyside-docs/PySide/QtGui/QLabel.html#PySide.QtGui.PySide.QtGui.QLabel.setBuddy)

QLineEditとQLableでひとまず使うメソッド


```python
#! coding:utf-8
import sys

from PySide.QtCore import *
from PySide.QtGui import *


class SimpleDialog(QDialog):

    def __init__(self, parent=None):
        super().__init__(parent)
        # UI : Line Edit
        self.lineEditInput = QLineEdit(self)
        self.lineEditInput.clear()
        self.lineEditInput.setText("")
        t = self.lineEditInput.text() # getter
        self.lineEditInput.setEchoMode(QLineEdit.Normal)  # 通常
        self.lineEditInput.setEchoMode(QLineEdit.NoEcho)  # 非表示
        self.lineEditInput.setEchoMode(QLineEdit.Password)  # ※印
        self.lineEditInput.setEchoMode(QLineEdit.PasswordEchoOnEdit)  # 編集終了後※印

        # UI : Label
        self.label = QLabel("&Edit", self)
        self.label.setText("name")
        t = self.label.text() # getter
        self.label.setFrameStyle(QFrame.Panel | QFrame.Sunken)
        self.label.setAlignment(Qt.AlignBottom | Qt.AlignRight)
        self.label.setBuddy(self.lineEditInput)

        # Layout
        layout = QVBoxLayout(self)
        layout.addWidget(self.label)
        layout.addWidget(self.lineEditInput)

        # Signal and Slot
        self.lineEditInput.textChanged.connect(self.label.setText)  # 同じ
        self.lineEditInput.textEdited.connect(self.label.setText)  # 同じ


if __name__ == '__main__':
    app = QApplication(sys.argv)
    dlg = SimpleDialog()
    dlg.show()
    sys.exit(app.exec_())

```