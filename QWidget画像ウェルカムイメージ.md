

## [QWidgetを使った画像描画](http://seesaawiki.jp/dice0128/d/QWidget%A4%F2%BB%C8%A4%C3%A4%BF%B2%E8%C1%FC%C9%C1%B2%E8)

```cpp

QCanvasWidget.h / メンバ変数とメンバ関数の追加
    // 仮想メソッドのオーバーライド
    void paintEvent(QPaintEvent*);

    // 保持画像
    QImage *image;

    // 公開メソッド
    bool load(QString file_path);

QCanvasWidget.cpp / 公開メソッド load( )
bool QCanvasWidget::load(QString file_path)
{
    this->image->load(file_path, 0);    // QImageのlocad()を呼び出し
}

QCanvasWidget.cpp / paintEvent( ); オーバーライド
void QCanvasWidget::paintEvent(QPaintEvent*)
{
    QPainter painter;
    painter.begin(this);

    if (!this->image->isNull()) {    // this->image  は QImage*
        QImage   scaled_image = this->image->scaled(this->width(), this->height(), Qt::IgnoreAspectRatio, Qt::FastTransformation); // サイズ変更
        // Qt::IgnoreAspectRatio  Qt::KeepAspectRatio  Qt::KeepAspectRatioByExpanding
        painter.drawPixmap(0, 0, QPixmap::fromImage(scaled_image, Qt::AutoColor));    // 描画
    }

    painter.end();
}
※ この例では毎回QPainterを構築している。速度的にはチューンナップの可能性がある。

QCanvasWidget.cpp / 構築子・解体子の追加
QCanvasWidget::QCanvasWidget(QWidget *parent) :
    QWidget(parent)
{
    this->image = new QImage();   // QImageを構築
}

QCanvasWidget::~QCanvasWidget()
{
    delete this->image;     // 解放
}
```