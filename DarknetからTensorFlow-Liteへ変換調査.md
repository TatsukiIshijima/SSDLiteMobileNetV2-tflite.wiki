### 環境構築(darknet編)
1. プロジェクトをクローン
```
git clone https://github.com/pjreddie/darknet
```
2. ディレクトリ移動
```
cd darknet
```
3. make 実行
```
make
```

### Darknet から TensorFlow 用にモデルと重みファイル変換
1. [DW2TF](https://github.com/jinyu121/DW2TF) をクローン
2. `cd DW2TF` でディレクトリ移動
3. `data` ディレクトリ配下にモデルの `.cfg`, `.weight` ファイルを配置
4. 以下コマンドで変換
```
python main.py \
    --cfg 'data/yolov3-tiny.cfg' \               モデルの設定ファイル（.cfg）
    --weights 'data/yolov3-tiny.weights' \       重みファイル(.weight)
    --output 'data/' \                           pb ファイル出力先ディレクトリ
    --prefix 'yolov3-tiny/' \                    ファイル名
    --gpu 0
```
5. 変換すると `data` 配下に上記例では `yolov3-tiny.ckpt.data-00000-of-00001`, `yolov3-tiny.ckpt.index`, `yolov3-tiny.ckpt.meta`, `yolov3-tiny.pb` が作成される
6. 以下スクリプトで 4.で作成した pb ファイルの入力層と出力層の名前を確認
```
import tensorflow as tf

if __name__ == '__main__':
	pb_file_path = "yolov3-tiny.pb"

	gf = tf.GraphDef()
	m_file = open(pb_file_path, 'rb')
	gf.ParseFromString(m_file.read())

	with open('model_structure.txt', 'a') as the_file:
		for n in gf.node:
			the_file.write(n.name + '\n')

	file = open('model_structure.txt', 'r')
	data = file.readlines()
	print("output name = ")
	print(data[len(data) - 1])

	print("Input name = ")
	file.seek(0)
	print(file.readline())
```

### シングル pb ファイル作成
7. 以下コマンドで `yolov3-tiny.ckpt.data-00000-of-00001`, `yolov3-tiny.ckpt.index`, `yolov3-tiny.ckpt.meta` を一つの pb ファイルにまとめる
```
freeze_graph \
    --input_graph yolov3-tiny.pb \                               4.で作成した pb ファイル
    --input_checkpoint yolov3-tiny.ckpt \                        4.で作成した ckpt ファイル
    --input_binary=true \
    --output_graph=freeze-yolov3-tiny.pb \                       出力 pb ファイル名（任意名）
    --output_node_names=yolov3-tiny/convolutional10/BiasAdd      6.で確認した出力層名(モデル毎に異なる)
```

### lite ファイルに変換
8. 以下コマンドで変換
```
tflite_convert \
    --graph_def_file=freeze-yolov3-tiny.pb \                6.で作成した pb ファイル
    --output_file=yolov3-tiny.tflite \                        出力ファイル名
    --input_format=TENSORFLOW_GRAPHDEF \
    --output_format=TFLITE \
    --input_shape=1,416,416,3 \                             入力層の形式（モデルによって異なるので注意）
    --input_array=yolov3-tiny/net1 \                        6.で確認した入力層名(モデル毎に異なる)
    --output_array=yolov3-tiny/convolutional10/BiasAdd \    6.で確認した出力層名(モデル毎に異なる)
    --inference_type=FLOAT \
    --input_data_type=FLOAT
```
9. `.lite` が作成される

### 備考
yolov3-tiny の出力は 1,13,13,255 の convolutional10/BiasAdd と 1,26,26,255 の convolutional13/BiasAdd があるっぽい


