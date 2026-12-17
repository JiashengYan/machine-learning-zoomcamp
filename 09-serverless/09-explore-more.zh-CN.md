---
prev_url: 08-summary.zh-CN.md
next_url: 10-updates.zh-CN.md
---
# 延伸学习

![同一套模型打包和推理流程可以用于不同平台的无服务器函数](images/09-explore-more-01-serverless-models-imagegen.jpg)

*图示：从接收请求到返回预测的流程，可以复用于不同云平台和模型。*

- 尝试 Google Cloud 和 Microsoft Azure 的同类无服务器服务。
- 在 AWS Lambda 上部署猫狗分类器及其他 Keras 模型。
- 除了 TensorFlow，也可以用 Lambda 部署 scikit-learn 和 XGBoost 模型。

### 用 AWS SAM CLI 部署

可以用 [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)（[入门指南](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)）通过容器镜像创建 Lambda 函数，减少手动配置容器和函数的工作。

1. 运行 `sam init`，按向导依次选择 **AWS Quick Start Templates**、应用类型 **Machine Learning**、Python 版本及 **TensorFlow Machine Learning Inference API** 模板。系统会生成一个 SAM 项目目录，其中包含 `app` 文件夹。
2. 把部署文件放进 `app`，包括 TensorFlow Lite 模型、`app.py` 和 `class_indices.json`。
3. 修改 `app/requirements.txt`，将 TensorFlow 换成 `tflite-runtime`。

   ```
   pillow==11.1.0
   requests==2.32.3
   numpy==1.26.4
   tflite-runtime==2.7.0
   ```

4. 调整 `app/Dockerfile`，复制所需文件并设置模型与类别文件路径。

   ```dockerfile
   FROM public.ecr.aws/lambda/python:3.9

   COPY requirements.txt ./
   RUN python3.9 -m pip install -r requirements.txt -t .

   COPY app.py ./
   COPY class_indices.json ./
   COPY classification_model.tflite ./

   ENV MODEL_PATH ./classification_model.tflite
   ENV CLASSES_PATH ./class_indices.json

   CMD ["app.lambda_handler"]
   ```

5. 在本地构建并测试。

   ```bash
   sam build --build-dir .aws-build
   sam local invoke -t .aws-build/template.yaml -e events/event.json
   ```

   将预期的 JSON 输入（如 `{"url": "http://bit.ly/mlbookcamp-pants"}`）写入 `app/events/event.json`。

6. 运行 `sam deploy --guided` 部署。SAM 会创建 ECR 仓库和 Lambda 函数。

<!-- nav:start -->
[← 上一节 · 本章小结](08-summary.zh-CN.md) · [下一节 · Python 3.12 与 TF Lite 2.17 →](10-updates.zh-CN.md)
<!-- nav:end -->
