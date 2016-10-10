

## Ubuntu 14.04

http://releases.ubuntu.com/14.04/

## Virtual Box

https://www.virtualbox.org/wiki/Downloads

## データサイエンティストを目指す人のpython環境構築 2016
[データサイエンティストを目指す人のpython環境構築 2016](http://qiita.com/y__sama/items/5b62d31cb7e6ed50f02c)

- linux: git + pyenv + anaconda(or miniconda)

### Linuxの場合

>システムにプリインストールでpythonが入っています。
多くは2.xなので、3.xと共存したいなと思います。
システムの方をうかつにさわるとはまります。
別途apt-get install python3などとして入れても、環境変数を自分で弄る必要があります。
anaconda単独だと実は問題があります。
curlやsqlite3,opensslなどを一緒にインストールして動作をのっとります。
推奨はpyenvを経由することです。
現在のpyenvはanacondaに対応しています。

### 環境構築方法
1. pyenvをインストールします。

```bash
$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
$ source ~/.bashrc
```

2. anacondaをインストールします。
 
>3系でも2系でもどっちでもいいですが、3で殆どの場合不都合が無いです。 pyenvで両方共存させることも可能ですが、condaで2/3の切り替えができるので片方でいいです。

```bash
$ pyenv install -l | grep ana
# 最新版を確認。anaconda3-2.5.0 (2系はanaconda-2.5.0)
# minicondaがいい人はminicondaを入れてください。
$ pyenv install anaconda3-2.5.0
$ pyenv rehash
$ pyenv global anaconda3-2.5.0
# anacondaをメインのpythonに設定。
$ echo 'export PATH="$PYENV_ROOT/versions/anaconda3-2.5.0/bin/:$PATH"' >> ~/.bashrc
$ source ~/.bashrc
# activateがpyenvとanacondaでバッティングするので、pathに明示しておく。
$ conda update conda
```
念のためconda自体をアップデートしておく。


