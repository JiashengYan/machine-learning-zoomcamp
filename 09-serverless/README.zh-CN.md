# 第 9 章 · 无服务器深度学习部署

**建议先读 9.1 和 9.2，再以[工作坊](workshop/README.zh-CN.md)为主完成实操。** 本章原有示例在对应的旧环境中仍可使用，但许多步骤已过时，无法直接用于较新的 Python 版本。需要通过 HTTP 调用函数时，9.7 仍有参考价值。

## 课程目录

- 9.1 [无服务器计算入门](01-intro.zh-CN.md)　用 AWS Lambda 和 TensorFlow Lite 把服装分类器部署为 Web 服务。
- 9.2 [AWS Lambda](02-aws-lambda.zh-CN.md)　在 AWS 控制台创建并测试函数，比较无服务器和常驻服务器的计费方式。
- 9.3 [TensorFlow Lite](03-tensorflow-lite.zh-CN.md)（已过时）　转换 Keras 模型，通过解释器执行推理，去掉对完整 TensorFlow 的依赖。
- 9.4 [为 Lambda 准备代码](04-preparing-code.zh-CN.md)（已过时）　将 Notebook 整理为 Python 预测函数与 Lambda 处理函数，在本地测试。
- 9.5 [制作 Docker 镜像](05-docker-image.zh-CN.md)（已过时）　将脚本和 TF Lite 模型打包为镜像，排查两个常见错误并在本地测试。
- 9.6 [创建 Lambda 函数](06-creating-lambda.zh-CN.md)（已过时）　推送镜像至 Amazon ECR，创建容器函数，配置超时和内存，估算费用。
- 9.7 [用 API Gateway 对外提供 Lambda 服务](07-api-gateway.zh-CN.md)　通过 API Gateway 提供 `POST /predict` 接口，用部署后的 URL 测试。
- 9.8 [本章小结](08-summary.zh-CN.md)　回顾 Lambda、Docker、TF Lite 的体积优势和 API Gateway。
- 9.9 [延伸学习](09-explore-more.zh-CN.md)　探索其他无服务器平台，用 AWS SAM CLI 部署 Lambda 容器。
- 9.10 [Python 3.12 与 TF Lite 2.17](10-updates.zh-CN.md)　固定 Python 3.10、NumPy 1.23.1 和 TF Lite 2.14，在 Lambda 上运行 TensorFlow 2.17 模型。

## 社区笔记

欢迎在这里或各节页面分享你的学习笔记。

- [Alvaro Navas 的笔记](https://github.com/ziritrion/ml-zoomcamp/blob/main/notes/09_serverless.md)
- [froukje 的笔记](https://github.com/froukje/ml-zoomcamp/blob/main/week9/Lecture_9_serverless.ipynb)
- [Memoona Tahira 的笔记](https://github.com/MemoonaTahira/MLZoomcamp2022/tree/main/Notes/Week_9-Serverless)
- [Oscar Garcia 的笔记](https://github.com/ozkary/machine-learning-engineering/tree/main/09-serverless)
- [Peter Ernicke 的笔记](https://knowmledge.com/category/courses/ml-zoomcamp/serverless-deployment/)
- [Maximilien Eyengue 的笔记](https://github.com/maxim-eyengue/Python-Codes/blob/main/ML_Zoomcamp_2024/09_serverless/Summary_Session_09.md)
- 在这里添加你的笔记
