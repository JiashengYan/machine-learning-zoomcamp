# 用无服务器架构部署机器学习和深度学习模型

[工作坊视频](https://www.youtube.com/watch?v=sHQaeVm5hT8)

本次工作坊更新了 [第 9 章无服务器部署](../README.zh-CN.md) 的实操内容。本章属于 [Machine Learning Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) 课程。

原课程分两步完成部署：

- 把模型转换成 TF Lite 格式。
- 用 Docker 和 Lambda 部署。

这条路线如今很难直接复用。较新版本的 TF Lite 很难在目标平台 Amazon Linux 上编译（参见[旧版方案](https://github.com/alexeygrigorev/tflite-aws-lambda)），体积也越来越大。

本次工作坊从头演示新的部署流程。先部署用 scikit-learn 训练的传统机器学习模型，再处理深度学习模型。

## 学习计划

- 创建简单的 AWS Lambda 函数。
- 用 Docker 部署 scikit-learn 模型。
- 用 ONNX 部署 Keras 和 TensorFlow 模型。
- 用 ONNX 部署 PyTorch 模型。

## 准备工作

- [准备 AWS 账户](https://mlbookcamp.com/article/aws)
- [安装 AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

## scikit-learn 模型

先训练一个简单的 scikit-learn 模型，稍后将它部署到云端。

这里使用稍作调整的 [train.py](train/train.py) 脚本，原脚本来自 [uv 与 FastAPI 工作坊](../../05-deployment/workshop/)。

```bash
cd train
uv sync
uv run python train.py
```

训练完成后会得到 [model.bin](train/model.bin)。这就是工作坊第一部分要部署的模型。

## AWS Lambda

先看一个最简单的 AWS Lambda 应用。它接收请求，读取其中的信息，再返回预测结果。

创建 `lambda_function.py` 文件（参见 [`lambda-sklearn/`](lambda-sklearn/)）。

```python
def predict_single(customer):
    # we will put our model here
    return 0.56

def lambda_handler(event, context):    
    print("Parameters:", event)
    customer = event['customer']
    prob = predict_single(customer)
    return {
        "churn_probability": prob,
        "churn": bool(prob >= 0.5)
    }
```

在 AWS 控制台按以下步骤部署：

1. 打开 **AWS → Lambda**，点击 **Create Function**。
2. 选择 **Author from scratch**，填写配置。
   - 函数名为 `churn-prediction`。
   - 运行时选择 Python 3.13。
   - 默认执行角色选择新建角色，保留默认选项即可。
   - 其他配置保持不变。
3. 把上面的代码放进函数编辑器。

部署后点击 **Test**，用下面的数据创建测试事件。

```json
{
  "customer": {
    "gender": "female",
    "seniorcitizen": 0,
    "partner": "yes",
    "dependents": "no",
    "phoneservice": "no",
    "multiplelines": "no_phone_service",
    "internetservice": "dsl",
    "onlinesecurity": "no",
    "onlinebackup": "yes",
    "deviceprotection": "no",
    "techsupport": "no",
    "streamingtv": "no",
    "streamingmovies": "no",
    "contract": "month-to-month",
    "paperlessbilling": "yes",
    "paymentmethod": "electronic_check",
    "tenure": 1,
    "monthlycharges": 29.85,
    "totalcharges": 29.85
  }
}
```

可以看到预测结果：

```json
{
  "churn_probability": 0.56,
  "churn": true
}
```

整个过程可以概括为：包含客户数据的事件触发 Lambda 函数，函数返回预测响应。

![客户事件触发 AWS Lambda 函数并收到预测结果](images/aws-lambda-invocation-prediction-imagegen.jpg)

也可以用命令行调用：

```bash
aws lambda invoke \
  --function-name churn-prediction \
  --cli-binary-format raw-in-base64-out \
  --payload file://lambda-1-simple/customer.json \
  output.json
```

或者先用 `pip install boto3` 安装 boto3，再从 Python 调用：

```python
import boto3
import json

lambda_client = boto3.client('lambda')

customer = ...

response = lambda_client.invoke(
    FunctionName='churn-prediction',
    InvocationType='RequestResponse',
    Payload=json.dumps(customer)
)

result = json.loads(response['Payload'].read())
print(json.dumps(result, indent=2))
```

还可以通过 API Gateway 将它开放为 Web 服务，详见 [第 9.7 节](../07-api-gateway.zh-CN.md)。

## 在本地用 Docker 运行 AWS Lambda

怎样接入真正的模型？先看模型加载代码。

```python
import pickle

with open('model.bin', 'rb') as f_in:
    pipeline = pickle.load(f_in)

def predict_single(customer):
    result = pipeline.predict_proba(customer)[0, 1]
    return float(result)
```

要在 Lambda 上运行这段代码，需要把依赖和代码打包在一起。scikit-learn 加上依赖后的体积超过 250 MB，超出了 Lambda 对 ZIP 部署包解压后大小的限制。

用 Docker 镜像打包就能绕开这项限制。先复制模型：

```bash
cp ../train/model.bin .
```

编写 Dockerfile，参考[这个示例](https://github.com/alexeygrigorev/workshops/blob/main/mlzoomcamp-fastapi-uv/Dockerfile)。

```dockerfile
FROM public.ecr.aws/lambda/python:3.13
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

COPY pyproject.toml uv.lock ./
RUN uv pip install --system -r <(uv export --format requirements-txt)

COPY lambda_function.py model.bin ./

CMD ["lambda_function.lambda_handler"]
```

构建镜像：

```bash
docker build -t churn-prediction-lambda .
```

运行容器：

```bash
docker run -it --rm -p 8080:8080  churn-prediction-lambda
```

测试容器：

```python
url = 'http://localhost:8080/2015-03-31/functions/function/invocations'

result = requests.post(url, json=customer).json()
print(result)
```

也可以执行：

```bash
python test.py
```

能在本地运行容器，就可以在部署到云端前完成大量测试。

## 将 Lambda 函数部署到 AWS

现在开始云端部署。由于使用 Docker，需要为镜像创建 ECR 仓库。

可以在网页上操作。为了节省时间，这里使用 AWS CLI。

```bash
aws ecr create-repository \
  --repository-name "churn-prediction-lambda" \
  --region "eu-west-1"
```

响应类似下面这样：

```json
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:eu-west-1:387546586013:repository/churn-prediction-lambda",
        "registryId": "387546586013",
        "repositoryName": "churn-prediction-lambda",
        "repositoryUri": "387546586013.dkr.ecr.eu-west-1.amazonaws.com/churn-prediction-lambda",
        "createdAt": "2025-08-15T11:21:46.389000+02:00",
        "imageTagMutability": "MUTABLE",
        "imageScanningConfiguration": {
            "scanOnPush": false
        },
        "encryptionConfiguration": {
            "encryptionType": "AES256"
        }
    }
}
```

找到 `repositoryUri` 字段。它的值类似 `"387546586013.dkr.ecr.eu-west-1.amazonaws.com/churn-prediction-lambda"`，由两部分组成：

- ECR 注册表地址 `387546586013.dkr.ecr.eu-west-1.amazonaws.com`，其中包含账户 ID 和区域。
- 仓库名 `churn-prediction-lambda`。

把 ECR 地址存入变量：

```bash
ECR_URL="387546586013.dkr.ecr.eu-west-1.amazonaws.com"
```

使用 Docker 登录：

```bash
aws ecr get-login-password \
  --region "eu-west-1" \
| docker login \
  --username AWS \
  --password-stdin ${ECR_URL}
```

给本地镜像设置指向远程仓库的标签，再推送到 ECR。

```bash
REMOTE_IMAGE_TAG="${ECR_URL}/churn-prediction-lambda:v1"

docker build -t churn-prediction-lambda .
docker tag churn-prediction-lambda ${REMOTE_IMAGE_TAG}
docker push ${REMOTE_IMAGE_TAG}
```

接下来打开 Lambda 控制台：

1. 点击 **Create function**，选择 **Container image**。
2. 命名为 `churn-prediction-docker`。
3. 选择刚推送的容器镜像，点击 **Create function**。
4. 必要时到 **Configuration → General Configuration → Edit**，把超时延长至 30 秒。
5. 沿用前面的测试方式。第一次执行可能需要拉取镜像并初始化，后续调用通常更快。

```json
{
  "customer": {
    "gender": "female",
    "seniorcitizen": 0,
    "partner": "yes",
    "dependents": "no",
    "phoneservice": "no",
    "multiplelines": "no_phone_service",
    "internetservice": "dsl",
    "onlinesecurity": "no",
    "onlinebackup": "yes",
    "deviceprotection": "no",
    "techsupport": "no",
    "streamingtv": "no",
    "streamingmovies": "no",
    "contract": "month-to-month",
    "paperlessbilling": "yes",
    "paymentmethod": "electronic_check",
    "tenure": 1,
    "monthlycharges": 29.85,
    "totalcharges": 29.85
  }
}
```

如果遇到 ECR 权限问题，创建名为 `Lambda-ECR-Read` 的策略。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:GetAuthorizationToken"
      ],
      "Resource": "arn:aws:ecr:eu-west-1:387546586013:repository/*"
    }
  ]
}
```

把这条策略附加到 Lambda 函数的执行角色上。

通过 AWS CLI 更新 Lambda 函数：

```bash
REMOTE_IMAGE_TAG="${ECR_URL}/churn-prediction-lambda:v2"

docker build -t churn-prediction-lambda .
docker tag churn-prediction-lambda ${REMOTE_IMAGE_TAG}
docker push ${REMOTE_IMAGE_TAG}


aws lambda update-function-code \
  --function-name churn-prediction-docker \
  --image-uri ${REMOTE_IMAGE_TAG} \
  --region eu-west-1
```

想了解更完整的部署过程，可以阅读 [`deploy.sh`](lambda-sklearn/deploy.sh)，也可以请 ChatGPT 逐步解释脚本。

调用函数的方式与之前相同，参见 [`invoke.py`](lambda-sklearn/invoke.py)。

## 在 AWS Lambda 上运行 TensorFlow 模型

之前我们在 AWS Lambda 上使用 TF Lite。这次改用 ONNX（Open Neural Network Exchange，开放神经网络交换格式）。

ONNX 的作用是让不同框架训练的模型可以转换成统一格式，再通过同一个运行时提供推理服务。

![Keras、PyTorch 等框架的模型可转换为 ONNX 格式，再由 ONNX Runtime 执行推理](images/onnx-framework-interoperability-imagegen.jpg)

沿用之前的 Keras 模型。它已用工作坊当时较新的 TensorFlow 版本重新训练，详见[训练过程](https://colab.research.google.com/drive/1GTkGkq1QKOtAL0wiMjYr-LOCpVgsAwyk?usp=sharing)。

下载模型：

```bash
wget https://github.com/DataTalksClub/machine-learning-zoomcamp/releases/download/dl-models/clothing-model-new.keras
```

转换分两步：

1. 将 Keras 模型转换为 TensorFlow 的 `saved_model` 格式。
2. 将 `saved_model` 转换为 ONNX。

第二步需要 tf2onnx，先安装它：

```bash
# normally you install it with pip like that:
# pip install tf2onnx
# but the last release (Jan 2025) doesn't contain numpy 2 update
# so install it from github directly:

pip install git+https://github.com/onnx/tensorflow-onnx.git
```

第一步，导出 TensorFlow 模型：

```python
from tensorflow import keras

model = keras.models.load_model('clothing-model-new.keras')
model.export("clothing-model-new_savedmodel")
```

第二步，转换成 ONNX：

```bash
python -m tf2onnx.convert \
    --saved-model clothing-model-new_savedmodel \
    --opset 13 \
    --output clothing-model-new.onnx
```

为了避免 TensorFlow 与 ONNX 之间的版本冲突，可以在 Docker 中完成转换。

```bash
cd convert 

# you can update it to the latest commit
COMMIT_ID=c34ac1d751427cf5d98023a21cce4c82b0cf96a1
TAG=${COMMIT_ID:0:7}

docker build \
  --build-arg COMMIT_ID=$COMMIT_ID \
  -t tensorflow-onnx-runtime:$TAG .

# it may take some time to build the image
# if you don't want to build it yourself, use my build:
# agrigorev/tensorflow-onnx-runtime

mkdir models

cp ../clothing-model-new.keras models/clothing-model-new.keras
cp ../convert-saved-model.py models/convert-saved-model.py

docker run -it --rm \
  -v $(pwd)/models:/models \
  tensorflow-onnx-runtime:$TAG


# on gitbash, you may need to do /$(pwd)/models
python convert-saved-model.py

python -m tf2onnx.convert \
    --saved-model clothing-model-new_savedmodel \
    --opset 13 \
    --output clothing-model-new.onnx

exit
```

也可以直接下载转换结果：

```bash
wget https://github.com/DataTalksClub/machine-learning-zoomcamp/releases/download/dl-models/clothing-model-new.onnx
```

模型已经保存为 ONNX 格式。和之前部署 TF Lite 一样，推理时只需安装相应的运行时，这里用 ONNX Runtime。

```bash
pip install onnxruntime
```

和原课程一样，我们希望预处理也能脱离 TensorFlow，所以使用 `keras-image-helper`。

```bash
pip install keras-image-helper
```

下面用 ONNX Runtime 进行预测。先准备推理会话：

```python
import onnxruntime as ort

onnx_model_path = "clothing-model-new.onnx"
session = ort.InferenceSession(onnx_model_path, providers=["CPUExecutionProvider"])

inputs = session.get_inputs()
outputs = session.get_outputs()

input_name = inputs[0].name
output_name = outputs[0].name
```

获取图片：

```python
from keras_image_helper import create_preprocessor

preprocessor = create_preprocessor('xception', target_size=(299, 299))

url = 'http://bit.ly/mlbookcamp-pants'
X = preprocessor.from_url(url)
```

执行预测：

```python
result = session.run([output_name], {input_name: X})
predictions = result[0][0].tolist()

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

dict(zip(classes, predictions))
```

将代码封装成 Lambda 函数：

```python
import onnxruntime as ort
from keras_image_helper import create_preprocessor

preprocessor = create_preprocessor("xception", target_size=(299, 299))

session = ort.InferenceSession(
    "clothing-model-new.onnx", providers=["CPUExecutionProvider"]
)
input_name = session.get_inputs()[0].name
output_name = session.get_outputs()[0].name

classes = [
    "dress",
    "hat",
    "longsleeve",
    "outwear",
    "pants",
    "shirt",
    "shoes",
    "shorts",
    "skirt",
    "t-shirt",
]


def predict(url):
    X = preprocessor.from_url(url)
    result = session.run([output_name], {input_name: X})
    float_predictions = result[0][0].tolist()
    return dict(zip(classes, float_predictions))


def lambda_handler(event, context):
    url = event["url"]
    result = predict(url)
    return result
```

编写 Dockerfile：

```dockerfile
FROM public.ecr.aws/lambda/python:3.13

RUN pip install onnxruntime keras-image-helper

COPY clothing-model-new.onnx clothing-model-new.onnx
COPY lambda_function.py ./

CMD ["lambda_function.lambda_handler"]
```

构建并运行：

```bash
docker build -t clothing-lambda-keras .
docker run -it --rm -p 8080:8080 clothing-lambda-keras
```

测试：

```python
import requests

url = 'http://localhost:8080/2015-03-31/functions/function/invocations'

request = {
    "url": "http://bit.ly/mlbookcamp-pants"
}

result = requests.post(url, json=request).json()
print(result)
```

## 在 AWS Lambda 上运行 PyTorch 模型

对 PyTorch 模型也可以沿用这套流程。先把模型转换为 ONNX，再复用之前的推理服务代码。

这里有一个[用 PyTorch 训练的模型](https://colab.research.google.com/drive/1_kvvbi_msBuTFkkdLxMEpB3mj-Jhh-Bc?usp=sharing)。

使用 PyTorch 时，可以在训练脚本中直接将模型导出为 ONNX。

```python
torch.onnx.export(
    model,
    input,
    onnx_path,
    ...
)
```

因此可以直接下载已经导出的模型：

```bash
wget https://github.com/DataTalksClub/machine-learning-zoomcamp/releases/download/dl-models/clothing_classifier_mobilenet_v2_latest.onnx
```

加载和运行 ONNX 模型的代码保持不变。需要调整的是图像预处理器，因为 PyTorch 模型使用的维度排列不同。`B` 表示批次大小，`C` 表示通道数，`W` 表示宽度，`H` 表示高度。

> **译注**　英文原文将转换方向写反了。配套脚本用 `X.transpose(0, 3, 1, 2)` 把输入图片从 `BHWC` 转为本例 PyTorch 模型所需的 `BCHW`。

细节见 [`lambda_function.py`](lambda-onnx/lambda_function.py) 或 [`test.ipynb`](lambda-onnx/test.ipynb)。

构建并运行：

```bash
docker build -t clothing-lambda-onnx .
docker run -it --rm -p 8080:8080 clothing-lambda-onnx
```

测试：

```bash
python test.py
```

至此就完成了部署。

## 小结

1. **部署 scikit-learn 模型**
   - 训练简单的客户流失预测模型。
   - 创建并测试 AWS Lambda 函数。
   - 用 Docker 容器打包，解决部署包大小限制。
   - 向 ECR 推送镜像，再通过容器镜像部署 Lambda 函数。
2. **用 ONNX 部署深度学习模型**
   - 把 TensorFlow/Keras 模型转换为 ONNX。
   - 把 PyTorch 模型转换为 ONNX。
   - 用 ONNX Runtime 高效执行推理。
   - 使用 Docker 部署深度学习模型。

## 下一步

- 接入 API Gateway，提供 Web 服务。
- 用 CloudWatch 实现监控和日志记录。
- 尝试用 AWS Step Functions 编排复杂的机器学习工作流。
- 探索用 AWS Batch 等服务运行训练任务。
