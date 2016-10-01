
## Test PyQt GUIs with QTest and unittest

http://johnnado.com/pyqt-qtest-example/

[source](https://bitbucket.org/jmcgeheeiv/pyqttestexample/src/cf039f1a83e390778854f6533adb261d14017d05/src/MargaritaMixerTest.py?at=default&fileviewer=file-view-default)

```python
import unittest

from PySide.QtTest import QTest

class TestApp(unittest.TestCase):
    def setUp(self):
        pass

    def test_btn_download(self):
        pass

if __name__ == '__main__':
    app = QApplication(sys.argv)
    unittest.main()
```