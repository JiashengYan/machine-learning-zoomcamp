---
video_url: "https://www.youtube.com/watch?v=OzZA4mSBE0Q&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 1419
code:
  - label: Notebook
    path: code/tensorflow-model.ipynb
prev_url: 02-aws-lambda.zh-CN.md
next_url: 04-preparing-code.zh-CN.md
---
# TensorFlow Lite

TensorFlow 体积很大，部署到云端时尤其需要考虑这一点。本节介绍轻量的 TensorFlow Lite，把服装分类模型转换为 TF Lite 格式，并逐步消除预测代码对完整 TensorFlow 的依赖。

> **注意**　本节材料已过时。更新后的操作步骤请参阅 [ONNX 工作坊](workshop/README.zh-CN.md)。

## 为什么要精简 TensorFlow

课程使用的 TensorFlow 包解压后约占 1.7 GB。部署时需要考虑以下因素。

- 早期 AWS Lambda 对部署包有 50 MB 的限制。使用 Docker 镜像部署时，上限约为 10 GB。虽然限制放宽了，体积仍然重要。
- 镜像越大，存储成本越高。即便 S3 价格相对便宜，也需要付费。
- 第一次调用 Lambda 函数时，AWS 需要下载镜像并初始化函数。较大的镜像可能延长启动时间，增加费用。
- 即使只执行 `import tensorflow`，加载这个庞大的库也要花时间，还会占用大量内存。

部署时可以换用 TensorFlow Lite 的推理运行时。调用 `model.predict(X)` 做的就是推理。上一章已经完成训练，线上服务只需根据输入给出预测。

## 用 Keras 运行模型

先用熟悉的 TensorFlow 和 Keras 跑通流程，再逐步替换各个部分。

我们选用的模型和上一章训练的模型相似，准确率略低，但效果仍然不错。可以从课程仓库的 Releases 页面下载。

```bash
wget https://github.com/DataTalksClub/machine-learning-zoomcamp/releases/download/chapter7-model/xception_v4_large_08_0.894.h5 -O clothing-model.h5
```

加载模型，准备识别一张裤子的照片。

```python
import numpy as np
import tensorflow as tf
from tensorflow import keras

model = keras.models.load_model('clothing-model.h5')
```

本例中可能看到 CUDA 或二进制文件未针对当前平台优化的警告，可以忽略。

```python
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.applications.xception import preprocess_input

img = load_img('pants.jpg', target_size=(299, 299))

x = np.array(img)
X = np.array([x])
X = preprocess_input(X)
```

读取图片，缩放到 299 × 299，转换成数组，再组成只含一张图片的批次，最后应用 Xception 的预处理。得到的 `X` 形状为 `(1, 299, 299, 3)`，即 1 张图片，宽高各 299 像素，3 个颜色通道。

```python
preds = model.predict(X)
```

![Keras 输出的分类得分中，裤子得分最高](images/03-tensorflow-lite-02-03-predictions-to-tflite-crisp.jpg)

原始输出是各类别的得分。为了方便阅读，把得分与上一章的类别名称配对。

```python
classes = [
    'dress',
    'hat',
    'longsleeve',
    'outwear',
    'pants',
    'shirt',
    'shoes',
    'shorts',
    'skirt',
    't-shirt'
]

dict(zip(classes, preds[0]))
```

对这张照片，`pants` 的得分明显最高。

## 把 Keras 模型转换为 TF Lite 格式

完整的 TensorFlow 包含 TensorFlow Lite 和转换器。先用转换器处理 Keras 模型。

```python
converter = tf.lite.TFLiteConverter.from_keras_model(model)

tflite_model = converter.convert()

with open('clothing-model.tflite', 'wb') as f_out:
    f_out.write(tflite_model)
```

转换器先把 Keras 模型保存成 TensorFlow 的序列化格式 SavedModel，再把 SavedModel 转成 TF Lite。磁盘上现在有原始文件 `clothing-model.h5` 和转换后的 `clothing-model.tflite`。

## 使用 TF Lite 模型

Keras 只需调用 `keras.models.load_model` 和 `model.predict`。TF Lite 则需要显式操作解释器，步骤稍多。

```python
import tensorflow.lite as tflite

interpreter = tflite.Interpreter(model_path='clothing-model.tflite')
interpreter.allocate_tensors()

input_index = interpreter.get_input_details()[0]['index']
output_index = interpreter.get_output_details()[0]['index']
```

逐步看这段代码：

1. 创建 `Interpreter`，传入转换后的模型路径。
2. 调用 `allocate_tensors()`，为模型运行分配张量内存，准备好权重等数据。Keras 会自动完成这一步。
3. 确定输入和输出张量的索引。`get_input_details()` 返回输入信息，单张图片的形状是 `299 × 299 × 3`。形状签名的首维 `-1` 表示批次大小可变。我们需要输入索引，才能把数据写到正确的位置。同样也要取出输出索引。这个模型只有一个输出张量，每张图片对应 10 个类别得分。有些模型会有多个输出张量。

实际推理时，用以下三步完成一次 `model.predict` 的工作。

```python
interpreter.set_tensor(input_index, X)
interpreter.invoke()
preds = interpreter.get_tensor(output_index)
```

- `set_tensor` 把预处理后的图片 `X` 写入解释器的输入张量。
- `invoke` 执行计算，让数据依次通过基础模型和各个网络层。
- `get_tensor` 从输出张量中取回结果。

预测结果与之前一致。模型相同，只是改由 TF Lite 执行。

## 去掉对 TensorFlow 的依赖

图像处理用到的 `load_img` 和 `preprocess_input` 都来自 TensorFlow。为了独立部署，还需要替换这两个函数。

Keras 的 `load_img` 底层通过 Python 图像库 PIL 读取图片和调整尺寸。我们可以直接使用 PIL。

```python
from PIL import Image

with Image.open('pants.jpg') as img:
    img = img.resize((299, 299), Image.NEAREST)
```

查看 Keras 源码可以发现，Xception 的 `preprocess_input` 核心只有两行。

```python
def preprocess_input(x):
    x /= 127.5
    x -= 1.
    return x
```

还要确保数组的数据类型是 `float32`。

```python
x = np.array(img, dtype='float32')
X = np.array([x])

X = preprocess_input(X)
```

把处理后的数据送入解释器，预测结果与之前一致。图像处理和推理现在只需要 NumPy、PIL 和 TF Lite。

## 用 keras-image-helper 简化预处理

小型库 keras-image-helper 会根据模型架构选择预处理方法。比如 Xception 使用前面介绍的 TensorFlow 模式，ResNet 使用 Caffe 模式。这样就不用逐个查看模型源码了。

```python
!pip install keras-image-helper
```

```python
import tflite_runtime.interpreter as tflite
from keras_image_helper import create_preprocessor

preprocessor = create_preprocessor('xception', target_size=(299, 299))
```

预处理器有两个常用方法。`from_path` 读取本地图片，`from_url` 根据网址下载图片。

```python
url = 'http://bit.ly/mlbookcamp-pants'
X = preprocessor.from_url(url)
```

预测结果保持一致。

## 单独使用 tflite-runtime

最后再处理导入方式。此前我们从 TensorFlow 中导入 TF Lite。

```python
import tensorflow.lite as tflite
```

TF Lite 官网的 Python 快速入门指南介绍了独立安装包，只包含推理所需的运行时。

```python
import tflite_runtime.interpreter as tflite
```

其余代码保持不变。部署到 AWS Lambda 时，只需带上这个小型推理运行时，就能省去完整的 TensorFlow。

下一节将把 Notebook 中的代码整理成 Python 脚本，为部署到 Lambda 做准备。

## 笔记

模型下载地址已更新。

```bash
wget https://github.com/DataTalksClub/machine-learning-zoomcamp/releases/download/chapter7-model/xception_v4_large_08_0.894.h5 -O clothing-model.h5
```

- 完整 TensorFlow 解压后约占 1.7 GB。
- 云服务和 Docker 容器部署都有体积限制。
- TF Lite 推理运行时体积小，适合用训练好的模型进行预测。
- 部署前先把 TensorFlow Keras 模型转换为 TensorFlow Lite 格式。

<!-- nav:start -->
[← 上一节 · AWS Lambda](02-aws-lambda.zh-CN.md) · [下一节 · 为 Lambda 准备代码 →](04-preparing-code.zh-CN.md)
<!-- nav:end -->
