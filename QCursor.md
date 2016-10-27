
## Wait カーソル
```python
try:
	QApplication.setOverrideCursor(QCursor(Qt.WaitCursor))
    pre_objes = OROSData.parse(pre_txt_path)
except (TypeError, IndexError) as e:
    QMessageBox.warning(self, self.tr("Warning! OROS Pressuer Data Parser"), str(e), QMessageBox.Ok)
    return None
finaly:
	# do lengthy process
	QApplication.restoreOverrideCursor()
```