# インストール
python3.3だとconda install , pip install でインストールできない。どうもおまじないが必要みたい。

```
 activate pyside33 # env
 conda install matplotlib -n pysde33
```

#### matplotlib examples userinterfaces | matplotlib
http://matplotlib.org/examples/user_interfaces/index.html

#### embedding_in_qt4.py | matplotlib
http://matplotlib.org/examples/user_interfaces/embedding_in_qt4.html

#### embedding_in_qt4_wtoolbar.py | matplotlib
http://matplotlib.org/examples/user_interfaces/embedding_in_qt4_wtoolbar.html

#### Embed Matplotlib into PyQt as a custom widget | stackoverflow
http://stackoverflow.com/questions/21250488/embed-matplotlib-into-pyqt-as-a-custom-widget

###基本

```python
import sys
import time
from PySide.QtGui import QApplication, QImage
from PySide.QtCore import Slot
from matplotlib import rcParams, use

rcParams['backend.qt4'] = 'PySide'
use('Qt4Agg')

from matplotlib.backends.backend_qt4agg import FigureCanvasQTAgg as FigureCanvas
from matplotlib.figure import Figure

import matplotlib.pyplot as plt
# plt.style.use('dark_background')
plt.style.use('seaborn-colorblind')

class FigQFCBased(FigureCanvas):
    """ FigureCanvasウィジェット """
    DEF_FONTSIZE=10

    def __init__(self, parent=None, width=5, height=4, dpi=72):
        # fiugrueの生成
        # self.fig = Figure(figsize=(width, height), dpi=dpi,
        #                   facecolor=[1, 1, 1], edgecolor=[0, 0, 0],
        #                   linewidth=1.0,
        #                   frameon=True, tight_layout=True)
        # fiugrueの生成
        self.fig = Figure(figsize=(width, height), dpi=dpi,
                          linewidth=1.0,
                          frameon=False, tight_layout=True)
        # コンストラクタ
        FigureCanvas.__init__(self, self.fig)
        # 親のウィジェットを生成
        self.setParent(parent)
        # サイズの設定
        # FigureCanvas.setSizePolicy(self, QtGui.QSizePolicy.Expanding,  QtGui.QSizePolicy.Expanding)
        # サイズの更新
        FigureCanvas.updateGeometry(self)

        # axesハンドルの生成
        self.axes = self.fig.add_subplot(111)
        # 再描画では上書きしない
        self.axes.hold(False)
        # 画像の初期表示
        self.compute_initial_fiugre()
    # ***************************************
    # 補助関数
    # ***************************************
    def copy_clipboard(self):
        from io import BytesIO

        buf = BytesIO()
        self.fig.savefig(buf)
        QApplication.clipboard().setImage(QImage.fromData(buf.getvalue()))
        buf.close()

    def canvas_update(self):
        self.draw()

    def compute_initial_fiugre(self):
        """グラフの軸の設定項目を書く"""
        self.axes.plot([0, 1], [0, 1])
        self.canvas_update()
        pass
```

### 
```
import matplotlib.pyplot as plt

fig = plt.figure()
axes = fig.add_subplot(111)

axes.set_autoscale_on(True)
axes.autoscale_view(True,True,True)

l1, = axes.plot([0,0.1,0.2],[1,1.1,1.2])
l2, = axes.plot([0,0.1,0.2],[-0.1,0,0.1])

l2.set_data([0,0.1,0.2],[-1,-0.9,-0.8])

plt.draw()
plt.show() #does not show auto scaled
```


### PySideで使う場合
```
class FigQFCWave(FigQFCBased):
    def __init__(self, *args, **kw):
        super().__init__(*args, **kw)
        self.setWindowTitle("figQFigureCanvasWave")
        self.setWindowFlags(Qt.WindowStaysOnTopHint)
        self.resize(640, 480)

        # timer = QTimer(self)
        # self.connect(timer, SIGNAL("timeout()"), self.autoplot)
        # timer.start(FC_FPS*1000)

        self._activetItemName = ""
        self.axes.grid(True)

    def plot(self, x, y, xlim=(0,1), ylim=(0,1), xlabel="time", ylabel="P", title="wave"):
        # self.axes.plot([0, 1], [0, 1])
        self.line = self.axes.plot(x, y)
        self.axes.set_xlim(xlim)
        self.axes.set_ylim(ylim)
        self.axes.set_xlabel(xlabel)
        self.axes.set_ylabel(ylabel)
        self.axes.set_title(title)
        self.axes.grid(True)
        self.canvas_update()

    def replot(self,x,y):
        # self.line[0].set_data(x, y)
        self.line[0].set_ydata(y)

        # ハンドラの取得
        canvas = self.line[0].figure.canvas
        axes = self.line[0].axes
        # restore the background region
        self.background = canvas.copy_from_bbox(self.line[0].axes.bbox)
        canvas.restore_region(self.background)
        # # redraw just the current rectangel
        axes.draw_artist(self.line[0])
        # # blit just the redrawn area
        canvas.blit(axes.bbox)
        self.line[0].figure.canvas.draw()
        self.canvas_update()
```

## 基本形
```python
line.figure.canvas.draw()

axes = line.axes

canvas = line.figure.canvas
```
## 軸のフォントサイズ

```python
# 凡例
self.axes.legend(legend, fontsize=7)
# 軸メモリ
self.axes.tick_params(labelsize=3)
# メモリの数
self.axes.locator_params(nbins=8, axis='y', tight=True)
self.axes.locator_params(nbins=5, axis='x', tight=True)
```


## 軸のリスケール
```python

xlim = axes.get_xlim()
ylim = axes.get_ylim()

# リスケール
axes = line.axes
axes.relim()
```


## STYLEを整える
http://qiita.com/eriksoon/items/b93030ba4dc686ecfbba

```python
import matplotlib.pyplot as plt
plt.style.use('default')
plt.style.use('bmh')
plt.style.use('dark_background')
plt.style.use('fivethirtyeight')
plt.style.use('ggplot')
plt.style.use('grayscale')
plt.style.use('seaborn-bright')
plt.style.use('seaborn-colorblind')
plt.style.use('seaborn-dark')
plt.style.use('seaborn-dark-palette')
plt.style.use('seaborn-darkgrid')
plt.style.use('seaborn-deep')
plt.style.use('seaborn-muted')
plt.style.use('seaborn-pastel')
plt.style.use('seaborn-ticks')
plt.style.use('seaborn-white')
plt.style.use('seaborn-whitegrid')
```