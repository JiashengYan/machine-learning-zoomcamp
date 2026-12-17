---
video_url: "https://www.youtube.com/watch?v=kBch5oD5BkY&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"
video_duration_seconds: 840
prev_url: 05-docker-image.zh-CN.md
next_url: 07-api-gateway.zh-CN.md
---
# 创建 Lambda 函数

上一节在本地制作并测试了 Docker 镜像。本节把它发布到 Amazon ECR，用镜像创建 Lambda 函数，配置超时和内存，在 AWS 控制台测试，最后估算费用。

> **注意**　本节材料已过时。更新后的操作步骤请参阅 [ONNX 工作坊](workshop/README.zh-CN.md)。

## 把镜像发布到 Amazon ECR

第 2 节创建第一个 Lambda 函数时选了 **Author from scratch**。这次选择 **Container image**（容器镜像）。Lambda 需要从镜像仓库获取镜像，我们将本地 Docker 镜像推送到 Amazon ECR（Elastic Container Registry，弹性容器镜像仓库）。

这里使用 AWS CLI。课程演示的机器上最初没有 `aws` 命令，先用 `pip install awscli` 安装，再运行一次 `aws configure` 配置凭证。创建仓库：

```bash
aws ecr create-repository --repository-name clothing-tflite-images
```

响应中包含刚创建的仓库信息。

```text
"registryId": "387546586013",
"repositoryName": "clothing-tflite-images",
"repositoryUri": "387546586013.dkr.ecr.eu-west-1.amazonaws.com/clothing-tflite-images"
```

仓库地址依次包含账户 ID、区域和仓库名。刷新控制台中的 ECR 页面，可以看到新仓库，目前里面还没有镜像。

这个仓库是私有的，推送前需要登录。课程所用的 AWS CLI 可以生成登录命令。

```bash
aws ecr get-login --no-include-email
```

输出的 `docker login` 命令会以明文显示密码。旧版命令包含 Docker 已不再接受的邮箱参数，因此加上 `--no-include-email`。演示时可以用 `sed` 遮盖输出中疑似密码的长字符串，把至少 20 个由数字、字母和等号等组成的 Base64 字符串替换成 `PASSWORD`。

```bash
aws ecr get-login --no-include-email | sed 's/[0-9a-zA-Z=]\{20,\}/PASSWORD/g'
```

实际登录时，用 `$(...)` 包住生成命令的语句，让 Bash 执行输出的命令。

```bash
$(aws ecr get-login --no-include-email)
```

可能会出现警告，关键是确认有 **Login Succeeded**。

接下来用变量拼出镜像的完整远程地址。

```bash
ACCOUNT=<ACCOUNT-ID>
REGION=eu-west-1
REGISTRY=clothing-tflite-images

PREFIX=${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com/${REGISTRY}

TAG=clothing-model-xception-v4-001

REMOTE_URI=${PREFIX}:${TAG}
```

远程 URI 由仓库 URI 和镜像标签组成。标签包含名称与版本，表示这是基于第 4 版 Xception 模型的第 1 版 Lambda 函数。

查看上一节构建的本地镜像名：

```bash
docker images
```

名称是 `clothing-model:latest`。给它打上远程 URI 对应的标签：

```bash
docker tag clothing-model:latest ${REMOTE_URI}
```

推送镜像：

```bash
docker push ${REMOTE_URI}
```

演示从 EC2 实例推送，速度很快。完成后刷新 ECR 控制台，就能看到带有该标签的镜像。

## 创建函数

回到 Lambda，点击 **Create function**，选择 **Container image**。将函数命名为 `clothing-classification`。镜像 URI 可以直接粘贴，也可以点击 **Browse images**，选中 ECR 仓库和刚推送的镜像。控制台会用摘要（digest）标识镜像。这里的摘要和刚才的标签指向同一份镜像。保留 `x86_64` 架构和其他默认设置，点击 **Create function**。

这次看不到代码预览，因为代码已经打包在容器镜像中。

## 测试与配置

按控制台提示创建名为 `pants` 的测试事件，正文如下。

```json
{
    "url": "http://bit.ly/mlbookcamp-pants"
}
```

点击 **Test**，调用失败：

```text
Task timed out after 3.00 seconds
```

默认超时为 3 秒，对这个模型来说太短。进入 **Configuration → General configuration → Edit**，将超时改为 30 秒，内存增至 1024 MB（1 GB），然后保存。首次调用要完成初始化、下载图片、导入依赖和加载模型，需要更多资源。

再次测试，调用成功。仍然是 `pants` 得分最高。这次预测由 AWS Lambda 在云端完成。

观察耗时。第一次调用执行了约 7 秒，此外还有初始化时间。再运行一次只需约 2 秒，也没有初始化耗时。因为运行环境已预热，库和模型都已加载好，可以直接处理请求。首次调用通常较慢，后续复用同一环境时会更快。

录制时的一次热启动调用耗时 2226 毫秒，配置内存 1024 MB，实际最多使用 270 MB，没有额外的初始化时间。

## 费用估算

搜索“AWS Lambda pricing”。价格与区域和配置的内存有关，演示选用爱尔兰区域。计算费用按执行毫秒数和配置内存计量，定价页面列出了不同内存配置下每毫秒的价格。

本例配置 1024 MB，实际峰值用量为 270 MB，识别一张图片约需 2 秒。原文按每毫秒 0.000000167 美元列出以下估算：

- 一张图片约 0.0000334 美元（原文算式为 `0.000000167 × 2000`）。
- 1 万张图片约 33 美分。
- 100 万张图片约 33 美元。

> **译注**　原文单价与结果相差 10 倍。按所列单价乘以 2000 毫秒，每张应为 0.000334 美元。若按每张 0.0000334 美元反推，单价应为每毫秒 0.0000000167 美元。以下保留课程中的估算，实际预算请按所选区域和架构的定价计算。

内存也影响速度。演示中再增加 0.5 GB 内存，函数会运行得更快。还可以比较 ARM 架构的价格。按课程估算，ARM 每毫秒更便宜，处理 100 万张图片的费用约为 27 美元，比 33 美元少约 6 美元。实际速度还需要测试。

测试模型、个人项目和低流量服务用 Lambda 做实验都很便宜。但规模大了就要注意成本。假设每天分类 100 万张图片，每百万张约 30 美元，一个模型每月就接近 1000 美元。

现在 Lambda 函数已经可以运行。下一节将通过 API Gateway 把它开放为 Web 服务。

<!-- nav:start -->
[← 上一节 · 制作 Docker 镜像](05-docker-image.zh-CN.md) · [下一节 · 用 API Gateway 对外提供 Lambda 服务 →](07-api-gateway.zh-CN.md)
<!-- nav:end -->
