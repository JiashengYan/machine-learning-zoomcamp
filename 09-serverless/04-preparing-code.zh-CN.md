---
video_url: "https://www.youtube.com/watch?v=XXBUivsHhec&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 241
code:
  - label: Lambda function
    path: code/lambda_function.py
prev_url: 03-tensorflow-lite.zh-CN.md
next_url: 05-docker-image.zh-CN.md
---
# 为 Lambda 准备代码

上一节在 Jupyter Notebook 中完成了推理代码。Lambda 需要 Python 脚本，这一节我们把代码移到脚本里，并在本地测试。

> **注意**　本节材料已过时。更新后的操作步骤请参阅 [ONNX 工作坊](workshop/README.zh-CN.md)。

## 从 Notebook 导出脚本

可以从 Jupyter 的 File 菜单下载 Python 文件，也可以用命令行工具 nbconvert。

```bash
jupyter nbconvert --to-script tensorflow-model.ipynb
```

转换后会得到同名的 Python 文件 `tensorflow-model.py`。打开看看。

脚本包含所有单元格转换后的代码，其中下载模型、试用 PIL、比较预测结果等步骤在线上都用不到。删去这些实验代码，只保留推理所需的模块导入、模型加载、预处理器初始化，以及下载图片、预测和后处理的逻辑。

## 编写 predict 函数

把整理好的代码封装成 `predict` 函数，参数是图片 URL。函数根据 URL 获取图片，执行推理，再将结果转换成字典。演示时先注释掉写死的测试地址，留到测试时再使用。

整理后的脚本如下。

```python
import tflite_runtime.interpreter as tflite
from keras_image_helper import create_preprocessor


preprocessor = create_preprocessor('xception', target_size=(299, 299))


interpreter = tflite.Interpreter(model_path='clothing-model.tflite')
interpreter.allocate_tensors()

input_index = interpreter.get_input_details()[0]['index']
output_index = interpreter.get_output_details()[0]['index']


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


def predict(url):
    X = preprocessor.from_url(url)

    interpreter.set_tensor(input_index, X)
    interpreter.invoke()
    preds = interpreter.get_tensor(output_index)

    return dict(zip(classes, preds[0]))
```

上节课已经去掉了对完整 TensorFlow 的依赖，这里直接使用精简后的代码。

## 编写 Lambda 处理函数

Lambda 通过 `lambda_handler` 进入我们的代码。它接收 `event` 和 `context` 两个参数。`event` 是包含请求参数的字典，其中有我们需要的 `url`。因此处理函数只需三行。

```python
def lambda_handler(event, context):
    url = event['url']
    result = predict(url)
    return result
```

将文件重命名为 `lambda_function.py`。本章 [代码目录](code/) 中的版本已经包含下一节要做的一处修复，即把 NumPy 的预测值转换成 Python 内置的浮点数。

## 本地测试

打开 IPython，导入脚本。

```python
import lambda_function
```

先用裤子照片的 URL 直接调用 `predict`。

```python
lambda_function.predict('http://bit.ly/mlbookcamp-pants')
```

函数成功下载并预处理了图片，执行预测后将结果转换为字典。得分和之前一样，`pants` 最高。

```python
{'dress': -1.8682901,
 'hat': -4.7612457,
 'longsleeve': -2.3169823,
 'outwear': -1.0625706,
 'pants': 9.8871565,
 'shirt': -2.8124304,
 'shoes': -3.6662836,
 'shorts': 3.200361,
 'skirt': -2.6023388,
 't-shirt': -4.835045}
```

再模拟 Lambda 调用处理函数的方式。构造一个包含 URL 的事件字典，调用 `lambda_handler`。代码用不到上下文，所以给 `context` 传入 `None`。

```python
event = {'url': 'http://bit.ly/mlbookcamp-pants'}
lambda_function.lambda_handler(event, None)
```

得到的预测字典与前面相同。

本地测试通过了，但代码还有一些问题，打包进 Docker 容器时就会遇到。上传到 Lambda 之前，要把代码和 TensorFlow Lite、keras-image-helper、NumPy 等依赖一起打包。下一节将编写 Dockerfile，并在本地测试容器。

<!-- nav:start -->
[← 上一节 · TensorFlow Lite](03-tensorflow-lite.zh-CN.md) · [下一节 · 制作 Docker 镜像 →](05-docker-image.zh-CN.md)
<!-- nav:end -->
