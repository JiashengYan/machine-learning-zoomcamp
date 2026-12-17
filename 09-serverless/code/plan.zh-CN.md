# 第 9 章 · 无服务器深度学习部署

本章将部署之前训练的服装分类模型。

## 9.1 无服务器计算入门

- 本周学习内容

## 9.2 AWS Lambda

- AWS Lambda 简介
- 比较无服务器部署和常驻服务器

## 9.3 TensorFlow Lite

- 为什么不用完整的 TensorFlow
- 转换模型
- 用 TF Lite 模型进行预测

## 9.4 为 Lambda 准备代码

- 从 Notebook 迁移到脚本
- 在本地测试

## 9.5 制作 Docker 镜像

- Lambda 基础镜像
- 编写 Dockerfile
- 选择兼容的 TF Lite wheel 包

## 9.6 创建 Lambda 函数

- 发布镜像到 AWS ECR
- 创建函数
- 配置函数
- 从 AWS 控制台测试函数
- 估算费用

## 9.7 用 API Gateway 对外提供 Lambda 服务

- 创建并配置网关

## 9.8 本章小结

- AWS Lambda 让我们无需管理服务器即可部署模型。
- TensorFlow Lite 的轻量运行时专注于推理。
- 将代码打包进 Docker 容器以便部署。
- 通过 API Gateway 对外提供 Lambda 函数。

## 9.9 延伸学习

- 试用 Google Cloud 和 Microsoft Azure 的同类无服务器服务。
- 用 Lambda 部署猫狗分类器和其他 Keras 模型。
- 除了 TensorFlow，Lambda 也支持部署 scikit-learn 和 XGBoost 模型。
