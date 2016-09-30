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