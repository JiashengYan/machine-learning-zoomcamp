---
prev_url: 09-explore-more.zh-CN.md
next_url: ../10-kubernetes/01-overview.md
---
# Python 3.12 与 TF Lite 2.17

撰写这份更新说明时，最新的 TF Lite 版本还不支持 Python 3.12。

一个可行的方案是用较早版本的 TF Lite 为 TensorFlow 2.17 创建的模型提供推理服务。课程使用 TF Lite 2.14 做过测试，本课程的深度学习模型可以在这套配置中正常运行。

![Python、NumPy 与 TensorFlow Lite 运行时需要使用相互兼容的版本](images/updates-01-runtime-compatibility-imagegen.jpg)

*图示：一起固定并测试各运行时组件的版本，避免混用不兼容的版本。*

首先使用 Python 3.10，选择 `public.ecr.aws/lambda/python:3.10` 作为基础镜像。

```docker 
FROM public.ecr.aws/lambda/python:3.10
```

然后安装 NumPy 1.23.1。

```docker
RUN pip install numpy==1.23.1
```

为 AWS Lambda 安装 TF Lite 解释器时，务必用 `--no-deps` 跳过依赖安装。

```docker
RUN pip install --no-deps https://github.com/alexeygrigorev/tflite-aws-lambda/raw/main/tflite/tflite_runtime-2.14.0-cp310-cp310-linux_x86_64.whl
```

否则 pip 可能会升级 NumPy，导致代码无法运行。这份 tflite-runtime 二进制包是用 NumPy 1.x 编译的，与 NumPy 2.x 不兼容。

<!-- nav:start -->
[← 上一节 · 延伸学习](09-explore-more.zh-CN.md) · [下一节 · Kubernetes 概览 →](../10-kubernetes/01-overview.md)
<!-- nav:end -->
