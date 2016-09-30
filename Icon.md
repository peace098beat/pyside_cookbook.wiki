## アイコンの作り方

## QLabel

icons.qrc
``xml
<RCC>
  <qresource prefix="/">
    <file>resource/stop_push.png</file>
    <file>resource/wav.png</file>
  </qresource>
</RCC>
```

pyside-rccを使ってqrcファイルから，バイナリが直接かかれたpythonコードを吐き出す
```bash
pyside-rcc -py3 icons.qrc > iconsloader.py
```



```python
# iconデータをインポート
import iconsloader

def MyWidget(QWidget):
    def __init__(self,parent=None):
        super().__init__(parent)
        self.wav_icon = QLabel(self)
        self.wav_icon.setMinimumWidth(50)
        self.wav_icon.setStyleSheet("image:url(:/resource/wav.png);") # どちらか選べる．
        self.wav_icon.setStyleSheet("border-image:url(:/resource/wav.png);") # どちらか選べる．
```


### QPushButton
QPushButtonの背景画像を変更するには[トリック](https://forum.qt.io/topic/40151/solved-scaled-background-image-using-stylesheet/3)が必要．`background-image`ではなくて`border-image`を使うことで設定できる．

```python
# btns
self.btn_allplay = QPushButton(self)
self.btn_allplay.setObjectName("btn_allplay")
self.btn_allplay.setStyleSheet(
    "#btn_allplay{border-image:url(:/resource/restart_default.png) 0 0 0 0 stretch stretch;}"
    "#btn_allplay:pressed{border-image:url(:/resource/restart_push.png) 0 0 0 0 stretch stretch;}")
self.btn_allplay.setFixedSize(QSize(25, 25))
self.hlayout.addWidget(self.btn_allplay)
```