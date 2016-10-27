```python
try:
    QApplication.setOverrideCursor(QCursor(Qt.WaitCursor))
    
    ...

except TypeError as e:
    QMessageBox.warning(self, self.tr("Warning! ******* "), str(e), QMessageBox.Ok)
    return None
finaly:
    # do lengthy process
    QApplication.restoreOverrideCursor()
```