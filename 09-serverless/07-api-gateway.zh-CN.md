---
video_url: "https://www.youtube.com/watch?v=wyZ9aqQOXvs&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 298
prev_url: 06-creating-lambda.zh-CN.md
next_url: 08-summary.zh-CN.md
---
# 用 API Gateway 对外提供 Lambda 服务

Lambda 函数已经能运行，但目前我们只在 AWS 控制台调用过它。本节用 API Gateway 把它开放为 Web 服务。通过这个 AWS 服务，可以用 HTTP 访问 Lambda 函数等多种 AWS 服务。

## 创建网关

在 AWS 控制台打开 API Gateway，新建 API。选择 **REST API**，点击 **Build**，命名为 `clothes-classification`，再点击 **Create API**。

REST API 按资源组织，资源通常以 `users`、`items` 这样的名词命名。这里沿用 Flask 课程中的 `/predict` 接口，把资源命名为 `predict`。

![在 API Gateway 中新建 REST API](images/07-api-gateway-01-create-rest-api-crisp.jpg)

创建 `predict` 资源，其他选项保持默认，无需设为代理资源。

![创建 predict 资源](images/07-api-gateway-02-create-resource-crisp.jpg)

## 添加 POST 方法

为资源创建方法，指定如何调用接口。我们要通过请求正文发送包含图片 URL 的 JSON，因此选 `POST`。

集成类型选择 **Lambda Function**，选中函数所在的区域和函数名 `clothing-classification`。无需启用代理集成，超时保持默认，点击 **Save**。

AWS 会提示需要修改 Lambda 函数权限，允许 API Gateway 调用它。点击 **OK** 授权后，网关就能调用函数了。

## 测试

点击带闪电图标的 **Test** 链接，把 `test.py` 脚本中的 JSON 填入请求正文。

```json
{
    "url": "http://bit.ly/mlbookcamp-pants"
}
```

![POST /predict 方法的测试页面](images/07-api-gateway-04-method-test-crisp.jpg)

运行测试。演示中耗时约 4 秒，响应正文包含熟悉的 10 个类别得分，`pants` 最高。响应里还有一些暂时用不到的元数据。再次测试时函数已经预热，速度会更快。

![测试响应的正文显示各类别得分](images/07-api-gateway-05-test-response-crisp.jpg)

## 部署 API

为了从控制台之外调用接口，需要部署 API 并取得 URL。打开 **Actions** 下拉菜单，选择 **Deploy API**。新建一个名为 `test` 的阶段（stage），点击 **Deploy**。

AWS 会给这个阶段分配 URL。修改 `test.py`，注释掉本地地址，换成网关 URL，并在末尾加上刚创建的资源路径 `/predict`。

![将 API 部署到新建的 test 阶段](images/07-api-gateway-06-deploy-stage-crisp.jpg)

```python
import requests

# url = 'http://localhost:8080/2015-03-31/functions/function/invocations'
url = 'https://pja3mfj786.execute-api.eu-west-1.amazonaws.com/test/predict'

data = {'url': 'http://bit.ly/mlbookcamp-pants'}

result = requests.post(url, json=data).json()
print(result)
```

运行脚本后，请求先到达 API Gateway。网关调用 Lambda 函数，拿到响应后转发给我们。这样 Lambda 函数就可以作为 Web 服务使用了。

## 注意访问权限

当前接口是公开的，任何知道 URL 的人都可以发起请求，包括看到演示地址的观众。在工作中部署服务时，务必考虑谁可以访问。API 密钥管理、身份验证与授权等超出本课程范围。学习时可以用临时接口做实验，正式上线前请与熟悉 AWS 的人员确认访问控制方案。

本章的动手演示到此结束。下一节回顾本章学到的内容。

<!-- nav:start -->
[← 上一节 · 创建 Lambda 函数](06-creating-lambda.zh-CN.md) · [下一节 · 本章小结 →](08-summary.zh-CN.md)
<!-- nav:end -->
