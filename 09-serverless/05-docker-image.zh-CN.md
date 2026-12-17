---
video_url: "https://www.youtube.com/watch?v=y4_YQjfOsDo&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 552
code:
  - label: Test script
    path: code/test.py
prev_url: 04-preparing-code.zh-CN.md
next_url: 06-creating-lambda.zh-CN.md
---
# 制作 Docker 镜像

上一节把 Notebook 转成了 Python 脚本，并在本地完成测试。本节将脚本和模型打包成 Docker 镜像，运行容器并发送测试请求，为部署到 AWS Lambda 做准备。

> **注意**　本节材料已过时。更新后的操作步骤请参阅 [ONNX 工作坊](workshop/README.zh-CN.md)。

## 编写 Dockerfile

创建名为 `Dockerfile` 的文件。第一行用 `FROM` 指定基础镜像。AWS 为 Lambda 提供了现成的基础镜像。访问 public.ecr.aws，进入公共镜像库，搜索“lambda python”，打开由 AWS Lambda 维护的 Python 镜像。在 **Image tags** 选项卡中可以看到所有标签。这里选择 Python 3.8。

接下来安装 keras-image-helper 和 TF Lite 运行时。和 Notebook 中一样，给 pip 指定 google-coral 项目的额外索引。

```dockerfile
FROM public.ecr.aws/lambda/python:3.8

RUN pip install keras-image-helper
RUN pip install --extra-index-url \
    https://google-coral.github.io/py-repo/ tflite_runtime

COPY clothing-model.tflite .
COPY lambda_function.py .

CMD [ "lambda_function.lambda_handler" ]
```

无需显式安装 NumPy 和 Pillow。keras-image-helper 依赖这两个库，tflite-runtime 也依赖 NumPy，pip 会自动安装。

两条 `COPY` 指令将模型和脚本复制进镜像。最后的 `CMD` 告诉 Lambda，入口是 `lambda_function.py` 文件中的 `lambda_handler` 函数。Lambda 基础镜像已经定义了 `ENTRYPOINT`，我们只需覆盖传给它的参数。

## 构建并运行镜像

构建镜像：

```bash
docker build -t clothing-model .
```

末尾的点表示使用当前目录作为构建上下文，默认读取其中的 Dockerfile。Docker 会拉取基础镜像并逐条执行指令。

启动容器：

```bash
docker run -it --rm -p 8080:8080 clothing-model:latest
```

Lambda 基础镜像监听 8080 端口，用 `-p 8080:8080` 将它映射到本机的 8080 端口。

## 测试容器

创建一个简短的 `test.py` 脚本，向容器发送请求，检查能否得到预测结果。

```python
import requests

url = 'http://localhost:8080/2015-03-31/functions/function/invocations'

data = {'url': 'http://bit.ly/mlbookcamp-pants'}

result = requests.post(url, json=data).json()
print(result)
```

URL 看起来有些特别。`/2015-03-31/functions/function/invocations` 是 Lambda 基础镜像提供的本地调用路径。我们用 POST 请求发送 JSON，正文包含裤子图片的 URL，和生产环境中要发送的内容相同。

运行脚本：

```bash
python test.py
```

这时会遇到第一个错误。

## 错误一：wheel 包的编译环境与容器不同

错误提示无法导入 `lambda_function`。底层 TF Lite 库在编译时依赖了容器中没有的 GLIBC 版本。

```text
Unable to import module 'lambda_function':
/lib64/libm.so.6: version `GLIBC_2.27' not found
(required by /var/lang/lib/python3.8/site-packages/tflite_runtime/...)
```

本例的 Lambda 基础镜像使用 Amazon Linux，属于与 CentOS 相关的发行版。我们从 google-coral 索引安装的二进制包面向 Ubuntu 等基于 Debian 的系统，所以能在讲师的笔记本电脑上运行，在容器里却无法加载。

解决方法是在与目标运行环境兼容的系统上编译 TF Lite。讲师已为 Amazon Linux 编译好 wheel 包并发布到 [tflite-aws-lambda](https://github.com/alexeygrigorev/tflite-aws-lambda) 仓库。仓库 README 介绍了如何针对不同版本的 Python 和 TensorFlow 自行编译。也可以直接使用现成的包。本例选用适配 Python 3.8 和 TensorFlow 2.7.0 的版本。

`pip install` 可以直接接收 wheel 文件的 URL，下载并安装它。替换 Dockerfile 中安装 tflite-runtime 的那一行：

```dockerfile
RUN pip install https://github.com/alexeygrigorev/tflite-aws-lambda/raw/main/tflite/tflite_runtime-2.7.0-cp38-cp38-linux_x86_64.whl
```

这里直接用 `pip install`，没有用 pipenv 等依赖管理工具。原因是本机和 Docker 镜像需要不同的二进制包，分开安装更方便。

重新构建镜像，再次启动容器并运行测试。

## 错误二：float32 无法序列化为 JSON

这次遇到的是之前在 Flask 课程中见过的问题。

```text
Unable to marshal response: Object of type float32 is not JSON
serializable
```

预测结果是包含 `float32` 值的 NumPy 数组。标准 JSON 编码器无法直接序列化这种 NumPy 类型。打开 `lambda_function.py`，在 `predict` 中将数组转换成列表。

```python
float_predictions = preds[0].tolist()

return dict(zip(classes, float_predictions))
```

`tolist()` 会把数组转换为普通的 Python 列表，其中的数值也转换为 Python 内置的浮点数，因而可以序列化。

再次构建、启动并测试。这次成功返回了类别得分字典，`pants` 得分最高。还可以看到请求耗时等统计信息。

至此，我们已将 Notebook 整理成脚本，把脚本和模型一起打包为 Docker 镜像，并验证了容器可以正常工作。下一节将镜像部署到 AWS Lambda。

## 笔记

关于 2024 年如何运行 TF Lite，请参阅[版本更新说明](10-updates.zh-CN.md)。

### 用 pip install 安装 TF Lite 二进制包

使用 pip 安装编译好的文件时，URL 必须直接指向文件内容。GitHub 文件展示页的 URL 无法用于安装。

正确写法：

```bash
pip install https://github.com/alexeygrigorev/tflite-aws-lambda/raw/main/tflite/tflite_runtime-2.14.0-cp310-cp310-linux_x86_64.whl
```

注意路径中的 `/raw/`。

下面的写法也正确：

```bash
pip install https://github.com/alexeygrigorev/tflite-aws-lambda/blob/main/tflite/tflite_runtime-2.14.0-cp310-cp310-linux_x86_64.whl?raw=true
```

上面的 wheel 适用于 Python 3.10。其他预编译版本可在[这里查看](https://github.com/alexeygrigorev/tflite-aws-lambda/tree/main/tflite)。

下面的写法无法安装：

```bash
pip install https://github.com/alexeygrigorev/tflite-aws-lambda/blob/main/tflite/tflite_runtime-2.14.0-cp310-cp310-linux_x86_64.whl
```

如果下载的文件不正确，会看到类似错误：

```
zipfile.BadZipFile: File is not a zip file
```

### 区分 ENTRYPOINT 和 CMD

详细解释见 https://stackoverflow.com/a/34245657 。

> `ENTRYPOINT` 指定容器启动时执行的命令。
> `CMD` 在这里指定传给 `ENTRYPOINT` 的参数。

Lambda 基础镜像已经设置好入口命令，只需覆盖入口参数。

<!-- nav:start -->
[← 上一节 · 为 Lambda 准备代码](04-preparing-code.zh-CN.md) · [下一节 · 创建 Lambda 函数 →](06-creating-lambda.zh-CN.md)
<!-- nav:end -->
