
### condaの使い方

```bash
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

## PySide用の仮想環境を作る
pysideはpipだとpython 3.3か2.7しか対応してないので、python 3.3をインストールする。

```
conda create --name pyside33 python=3.3 pyside
```

インポートエラーがでなければ成功。
```python
#! coding:utf-8
""" main.py """
from PySide.QtGui import *
from PySide.QtCore import *
```