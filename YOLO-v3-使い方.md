### YOLO v3
### Github
[keras-yolo3](https://github.com/qqwweee/keras-yolo3)
### 使い方（実行編）
1. 以下コマンドでプロジェクトをクローン
```
git clone https://github.com/qqwweee/keras-yolo3.git
```
2. `cd keras-yolo3` でディレクトリ移動
3. YOLO v3 の学習済み重みパラメータを以下コマンドでダウンロード
```
wget https://pjreddie.com/media/files/yolov3.weights
```
YOLO v3 tiny の学習済み重みパラメータは以下
```
wget https://pjreddie.com/media/files/yolov3-tiny.weights
```
4. ダウンロードした重みパラメータを keras で使えるように以下で変換  
YOLO v3
```
python convert.py yolov3.cfg yolov3.weights model_data/yolov3.h5
```
YOLO v3 tiny
```
python convert.py yolov3-tiny.cfg yolov3-tiny.weights model_data/yolov3-tiny.h5
```
5. `yolo.py` でクラスを定義している以下部分で 4. で変換したファイルを指定する  
YOLO v3
```
class YOLO(object):
    _defaults = {
        "model_path": 'model_data/yolov3.h5',
        "anchors_path": 'model_data/yolo_anchors.txt',
        "classes_path": 'model_data/coco_classes.txt',
        "score" : 0.3,
        "iou" : 0.45,
        "model_image_size" : (416, 416),
        "gpu_num" : 1,
    }
```
YOLO v3 tiny
```
class YOLO(object):
    _defaults = {
        "model_path": 'model_data/yolov3-tiny.h5',
        "anchors_path": 'model_data/tiny_yolo_anchors.txt',
        "classes_path": 'model_data/coco_classes.txt',
        "score" : 0.3,
        "iou" : 0.45,
        "model_image_size" : (416, 416),
        "gpu_num" : 1,
    }
```
6. `yolo.py` の最後尾に以下を追加し、実行すると `Image.open` で指定した画像を対象として検出結果が画像中に矩形とログで表示される
```
if __name__ == '__main__':
    image = Image.open('penguins.png')
    image = YOLO().detect_image(image)
    image.show()
```

### 参考
[KerasのYOLO-v3を動かしたった](https://qiita.com/yoyoyo_/items/10d550b03b4b9c175d9c)