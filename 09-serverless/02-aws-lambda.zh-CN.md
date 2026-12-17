---
video_url: "https://www.youtube.com/watch?v=_UX8-2WhHZo&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 437
prev_url: 01-intro.zh-CN.md
next_url: 03-tensorflow-lite.zh-CN.md
---
# AWS Lambda

本节介绍 AWS Lambda，比较无服务器部署和自行运行服务器的区别，并在 AWS 控制台中创建、测试一个简单函数。

## 什么是 AWS Lambda

打开 AWS 控制台，搜索“lambda”。服务名称旁边的介绍概括了它的用途：“运行代码，无需操心服务器。”

我们只需编写函数。创建 EC2 实例、管理服务器等工作由 Lambda 处理。

几节课前我们用过 AWS Elastic Beanstalk，它会在后台为我们创建服务器。使用 Lambda 时，我们无需管理具体的服务器。“无服务器”（serverless）指的就是这一点。

## 创建函数

进入 Lambda 可以看到已有的函数。新建一个函数，选择 **Author from scratch**（从头编写）。名称可以自定，这里用 `mlzoomcamp-test`。再选择运行时，演示用 Python 3.9，这个例子对版本没有特别要求。

还可以选择处理器架构。除了 `x86_64`，AWS 也提供 `arm64`。录制视频的电脑采用 ARM 架构，有兴趣可以试试。这里先用常见的 `x86_64`，其他选项保持默认，点击 **Create function**。

## Lambda 处理函数

创建完成后，浏览器会显示 `lambda_function.py`。其中的 `lambda_handler` 接收两个参数。删掉默认代码，换成下面的示例。调用方会收到函数的返回值，我们先返回 `PONG`，和第 5 章测试 Flask 时一样。

```python
import json

def lambda_handler(event, context):
    print("parameters: ", event)
    return "PONG"
```

重点看 `event`，它包含调用方传入的数据。这里发送的 JSON 对象会转换成 Python 字典。可以打印这个字典查看内容，也可以读取并处理其中的字段。这个例子暂时用不到 `context`。

## 测试函数

点击 **Test**，在 **Configure test event** 对话框中创建一个名为 `test` 的测试事件。事件内容会传给 `event` 参数。

再次点击 **Test**，返回的可能还是默认代码的结果。注意按钮旁的 **Changes not deployed**（更改尚未部署）。先点击 **Deploy**，再点击 **Test**。现在可以看到返回值 `PONG`，以及日志中打印的测试事件内容。

为了模拟图片分类请求，把测试事件改为包含 URL 的 JSON 对象。

```json
{
    "url": "some-url-of-pants"
}
```

修改处理函数，读取这个参数。

```python
import json

def lambda_handler(event, context):
    print("parameters: ", event)
    url = event['url']
    return {"prediction": "pants"}
```

部署并测试，就能在日志中看到传入的 URL。现在还没有处理图片。接入模型时，在这里调用 `results = predict(url)`，再返回结果即可。整个流程只有编写、部署和测试函数，无需创建 EC2 实例。

响应正文如下。

```json
{"prediction": "pants"}
```

## 无服务器部署与常驻服务器

Lambda 的第一个好处是省去模型服务的基础设施管理。第二个好处是按请求和计算用量计费。在本例的按需模式下，没有请求时就没有函数执行费用。

假设用户白天频繁使用模型，夜里没有请求。常驻服务器即使整夜空闲也要付费。使用 Lambda 时，夜里没有调用就没有这部分支出。

![手绘流量与成本示意图。白天有请求并产生费用，夜间没有请求和执行费用](images/02-aws-lambda-07-serverless-vs-serverful-imagegen.jpg)

不再需要某个函数时，在 **Actions** 中选择 **Delete function** 即可删除。

## 实例：管理动态邀请链接

我的账户里有两个 Lambda 函数。其中一个用来帮助大家加入 DataTalks.Club 的 Slack 社区。访问 join.datatalks.club 时，浏览器会跳转到当前有效的邀请链接。

邀请链接会过期，如果到处发布原始链接，每次都得逐一更新。现在只公开一个固定地址，背后用简单的 JavaScript Lambda 函数负责重定向。真正的邀请 URL 存在配置中，过期后只要编辑函数配置，替换一次链接就行。

按录课时的免费额度，每个账户每月有 100 万次免费请求和 40 万 GB·秒的计算时间。这个函数当时的用量一直在额度内，所以没有产生费用。未来访问量增大后可能需要付费。

Lambda 很方便，但完整的 TensorFlow 体积较大。下一节我们来使用轻量版 TensorFlow Lite。

## 笔记

AWS Lambda 是一项**无服务器计算服务**，可以直接运行代码，由 AWS 管理服务器。

### 🛠️ 配置 Lambda 函数

1. 在 AWS 管理控制台搜索 `Lambda`。
2. 选择 `Author from scratch`，填写函数名（如 `mlzoomcamp-test`），选择运行时（如 `Python 3.9`）和架构（`x86_64`）。
3. 了解两个参数。
   - `event` 包含输入数据，例如 JSON 请求内容。
   - `context` 提供本次调用、配置和执行环境的信息。
4. 编辑 `lambda_function.py`，加入自己的逻辑。例如：

     ```python
     def lambda_handler(event, context):
         print("Parameters:", event) # Print input parameters
         url = event["url"]  # Extract URL from input
         return {"prediction": "clothes"}  # Sample response
     ```

### 🚀 测试与部署

1. 创建测试事件，用模拟输入代表真实数据。
2. 保存并部署修改，让更新生效。
3. 用测试事件运行函数，检查结果。

### ✅ AWS Lambda 的优点

- 无需配置和管理服务器。
- 按请求和计算时间计费，按需运行时空闲不计执行费。
- 随请求量自动扩缩容。
- AWS 负责基础设施，开发者可以专注于代码。

### 🌐 动态链接管理

DataTalks.Club 用 Lambda 从配置中读取最新的邀请地址并自动重定向。邀请链接过期后只需更新配置，用户仍可使用原来的入口。

### 免费额度

课程示例采用的每月免费额度为 100 万次请求和 40 万 GB·秒计算时间。

<!-- nav:start -->
[← 上一节 · 无服务器计算入门](01-intro.zh-CN.md) · [下一节 · TensorFlow Lite →](03-tensorflow-lite.zh-CN.md)
<!-- nav:end -->
