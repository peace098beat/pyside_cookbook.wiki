# Document
[PyInstaller official](https://pythonhosted.org/PyInstaller/usage.html#general-options)

```
pyinstaller appmain.py --onefile -w --clean -i icon.icon
```
# Failed to execute script *****
```bash
PyInstallerでmatplotlibをインポートしたスクリプトでエラー
Failed to execute script pyi_rth_pkgres
```

> ISSUE 
https://github.com/pyinstaller/pyinstaller/issues/2137

I have fixed this problem by following the steps:
Uninstall the PyInstaller downloaded from http://www.pyinstaller.org/
```bash
pip uninstall pyinstaller
```
Install the PyInstaller from the GitHub developer repository
```bash
pip install https://github.com/pyinstaller/pyinstaller/archive/develop.zip
```
Still not clear to me why the main site http://www.pyinstaller.org/ does not have the latest release?
Thanks

# .confファイルを含める

http://stackoverflow.com/questions/7838606/pyinstaller-seems-not-to-find-a-data-file

```python
my_project_tree = Tree('./')

exe = EXE(pyz,
          a.scripts,
          a.binaries,
          a.zipfiles,
          a.datas,
          my_project_tree,
          ...)

```


```python
Firstly, it might be wise to do a print config_file / os.path.exists(config_file) before reading it, so you can be sure where the file is and if python can find it.

As to actually accessing it, os.path.split(__file__) looks almost correct, but I'm not sure it works properly under pyinstaller - the proper way of packing files is to add them to the .spec file, pyinstaller will then load them at compile time and unpack them to $_MEIPASS2/ at run time. To get the _MEIPASS2 dir in packed-mode and use the local directory in unpacked (development) mode, I use this:

def resource_path(relative):
    return os.path.join(
        os.environ.get(
            "_MEIPASS2",
            os.path.abspath(".")
        ),
        relative
    )


# in development
>>> resource_path("logging.conf")
"/home/shish/src/my_app/logging.conf"

# in deployment
>>> resource_path("logging.conf")
"/tmp/_MEI34121/logging.conf"
```