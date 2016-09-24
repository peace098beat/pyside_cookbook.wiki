# 実際に使えるPySide

## 環境構築

### Anacondaをインストール

https://www.continuum.io/downloads

インストールするPythonのヴァージョンは?

もしいまからpythonを始めるのなら、Python3系をインストールする。今使っているモジュールやライブライが2系しか使えないのなら2系をインストール.
(ヴァージョン管理で後から変えられるのであまり気にしなくていい)

32bit?64bit?

(後々PyInstallerやPy2exeでexe配布するなら32bitにしておくのが無難)

```console
> python -V
Python 3.5.2 :: Anaconda 4.1.1 (32-bit)

> python
Python 3.5.2 |Anaconda 4.1.1 (32-bit)| (default, Jul  5 2016, 11:45:57) [MSC v.1900 32 bit (Intel)] on win32
```

### 環境の構築

anacondaは`conda create`コマンドで仮想環境を構築できる.

```python
conda create --name 環境名(任意) python=構築するpythonのヴァージョン

conda create --name pyqt34 python=3.4

conda create --name pyside34 python=3.4

conda create --name pyqt27 python=2.7

conda create --name pyside27 python=2.7
```
※ pysideは別にいまインストールする必要はない。
自分に合った環境を構築する。これはインストールしたAnaconaのPythonのヴァージョンは関係ない.


### condaの使い方

```
# env を作る
conda create --name your_env_name python=2.7 numpy scipy

# envのリストを見る
conda info -e / conda info --env

# envに入る
activate your_env_name

# envを削除
conda remove your_env_name

# パッケージのインストール
conda install pyqt
# conda installでインストールできない場合
pip install pyqt

# パッケージのリスト
conda list / pip list

# パッケージのリストのエクスポート
pip freeze > package.txt

```

### pysideのインストール
```
pip install pyside
```
condaではインストールしない。`pyside-uic`が使えなくなる

### PySide(PyQt)のインポート

try:
   from PySide.QtCore import *
   from PySide.QtGui import *
except:
   try:
       from PyQt4.QtCore import *
       from PyQt4.QtGui import *
   except:
       raise Exception('Error load PyQt or PySide')

### qtDesigner
Windowsパスの追加. Windowsの環境変数へ以下のパスを追加する。これでpyside-uicが使えるようになる。
```python
C:\Users\FiFi\Anaconda3(32bit)\envs\pyside33\Lib\site-packages\PySide
```

### QTest
PyQtにはGUI部品を操作しテストできるモジュールが準備されている。

http://johnnado.com/pyqt-qtest-example/