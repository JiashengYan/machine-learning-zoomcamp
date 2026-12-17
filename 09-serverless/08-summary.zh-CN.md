---
video_url: "https://www.youtube.com/watch?v=bu3nPiHCNLU&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 224
prev_url: 07-api-gateway.zh-CN.md
next_url: 09-explore-more.zh-CN.md
---
# 本章小结

本节回顾如何用 AWS Lambda 和 TensorFlow Lite 部署深度学习模型。

## AWS Lambda

使用 Lambda 部署模型时，只需定义一个接收请求并返回响应的处理函数。名称可以自定，只要入口配置与实际函数名一致即可，不一定要叫 `lambda_handler`。把它部署到 Lambda 后，服务器管理工作由 AWS 负责。

本例按需调用，收到请求、计算并返回结果时才产生函数执行费用。没有请求的空闲时段不产生这项费用，因此很适合低流量服务。我也经常在个人项目里使用 Lambda，第 2 节的邀请链接就是一个例子。

## Docker

我们将代码打包到 Docker 镜像里。这样可以先在本地运行和测试容器，确认依赖与执行环境正常，再部署到 Lambda，减少环境差异带来的意外。

部署后，我们调高了函数内存、延长了超时时间，再通过 API Gateway 向外提供服务。

## TensorFlow Lite

本章还介绍了专注于推理的 TensorFlow Lite 运行时。它体积很小，但比 Keras 的 `model.predict` 需要更多代码。

看看体积上的差别。TF Lite 运行时的 wheel 包只有约 2～3 MB，针对不同的 Python 和 TensorFlow 版本都有预编译包。

相比之下，TensorFlow 2.7.0 的 wheel 包压缩后就接近 500 MB，解压后更大。第 3 节看到的安装体积是 1.7 GB。采用 TF Lite 后，安装包体积能缩小约两个数量级，对部署十分有利。

## 延伸学习

- 比较其他云厂商的无服务器部署方式。Google Cloud 和 Microsoft Azure 都有类似服务，可以亲自试试，看看哪种更适合自己的项目。
- 换一个模型部署。例如课程原版作业要求把上一章训练的猫狗分类器部署到 Lambda。
- Lambda 也适合传统机器学习模型，如 XGBoost 和 scikit-learn 的线性回归。可以在结课项目中尝试。

下周将介绍另一种部署机器学习模型的方案：Kubernetes。

<!-- nav:start -->
[← 上一节 · 用 API Gateway 对外提供 Lambda 服务](07-api-gateway.zh-CN.md) · [下一节 · 延伸学习 →](09-explore-more.zh-CN.md)
<!-- nav:end -->
