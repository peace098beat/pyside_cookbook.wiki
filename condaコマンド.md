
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