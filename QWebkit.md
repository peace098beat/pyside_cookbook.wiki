```python
# ブラウザの作成
self.browser = QWebView(self)
# URLの設定
self.browser.load(QUrl('http://localhost/Recomen/www/strong-player.html'))
# レイアウトにアタッチ
vbox.addWidget(self.browser)
# 親レイアウトに合わせて伸縮する設定
# self.setSizePolicy(QSizePolicy.Expanding, QSizePolicy.Expanding)
self.setSizePolicy(QSizePolicy.Fixed, QSizePolicy.Fixed)
```