---
video_url: "https://www.youtube.com/watch?v=JLIVwIsU6RA&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 184
prev_url: ../08-deep-learning/15-install.md
next_url: 02-aws-lambda.zh-CN.md
---
# 无服务器计算入门

上一章我们训练了一个识别服装的神经网络。这一章要用 AWS Lambda 和 TensorFlow Lite 把模型部署成网站可以调用的服务。

关于 2024 年如何运行 TF Lite，请参阅[版本更新说明](10-updates.zh-CN.md)。

## 应用场景

回顾一下上一章的分类信息网站。用户可以在网站上发布待售物品。比如有人要卖一条裤子，就用手机给裤子拍张照片，上传到网站。

网站把照片发给服装分类服务。服务识别出裤子后，网站就可以帮用户预填类别，并提示用户：“看起来你想卖一条裤子，我们已经为你选好了裤子分类。”

![用户上传裤子的照片，网站把照片发给服装分类服务，服务返回 pants](images/01-intro-01-clothes-classification-use-case-imagegen.jpg)

上一章解决了训练问题。我们用 Keras 和 TensorFlow 训练了一个能区分多种服装的图像分类模型。现在模型已经训练好了，怎样把它变成网站可以调用的服务？

## 用 AWS Lambda 部署

AWS Lambda 能部署多种应用，机器学习模型就是其中之一。

我们把裤子照片的 URL 发给部署在 Lambda 上的模型，服务会返回多个类别及其得分。其中一项是 `pants`（裤子）。网站据此把识别结果展示给用户。

![向 AWS Lambda 上的模型发送图片 URL，得到各类别及其得分](images/01-intro-02-aws-lambda-deployment-imagegen.jpg)

Lambda 函数内部会使用更轻量的 TensorFlow Lite。后面的课程会解释为什么它更适合这个场景。

![Lambda 函数内部使用 TensorFlow Lite 为图片打分](images/01-intro-03-lambda-uses-tf-lite-imagegen.jpg)

## 学习计划

- 了解 AWS Lambda 的工作方式，比较几种模型部署方案。
- 了解 TensorFlow Lite 的特点，以及在这个场景下选择它的原因。
- 将之前训练的模型转换为 TensorFlow Lite 格式，在 Lambda 中使用。
- 把模型、代码和依赖打包成 Docker 镜像，部署到 AWS Lambda。
- 通过 API Gateway 把 Lambda 函数开放为 Web 服务。

下一节从 AWS Lambda 开始，看看它与其他部署方式有何区别。

## 笔记

上节课用 `Keras` 和 `TensorFlow` 训练的模型能识别用户上传的 👕 T 恤、👖 裤子等服装。本周聚焦深度学习模型的云端部署。我们将使用 **AWS Lambda** 运行代码，免去管理服务器的工作，并用 `TensorFlow Lite` 执行推理。

<!-- nav:start -->
[← 上一节 · 安装 TensorFlow](../08-deep-learning/15-install.md) · [下一节 · AWS Lambda →](02-aws-lambda.zh-CN.md)
<!-- nav:end -->
