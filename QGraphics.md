
```python
# 処理系おまじない 
self.setCacheMode(QGraphicsView.CacheBackground)
self.setRenderHints(QPainter.Antialiasing | QPainter.SmoothPixmapTransform | QPainter.TextAntialiasing)
```
```python
localRect  = self.boundingRect()         # 自身の矩形範囲
```