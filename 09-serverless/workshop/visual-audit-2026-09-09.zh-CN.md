# 无服务器部署工作坊图片审查

- 审查对象：`cohorts/2026/09-serverless/workshop/README.md`
- 源视频：[sHQaeVm5hT8](https://www.youtube.com/watch?v=sHQaeVm5hT8)
- 审查日期：2026-09-09

## 结论

源视频通过记录在案的 DataImpulse 渠道获取，并用 `ffprobe` 验证。最终发布两张去除干扰信息的概念图：

1. 客户事件触发 AWS Lambda 函数，收到预测响应。
2. 不同框架通过 ONNX 格式与 ONNX Runtime 实现互操作。

原始截图不予发布。它们包含 AWS、浏览器或编辑器的临时状态、需要准确呈现的代码或数值、讲师或 Zoom 叠层，或容易造成误解的搜索面板。准确的代码、命令、URL、JSON、表格和数值输出直接保留在 README 中。

## 素材来源与处理流程

- 源文件：`/home/alexey/git/.tmp/ml-workshop-videos/sHQaeVm5hT8.mp4`
- 源文件 SHA-256：`06fb0c38bede2f7e98aae97c1e5095be7ade0cfb7f2745eb0d1acedcf027786e`
- 视频属性：`640x360`，H.264/AAC，`5528.903401` 秒，`184016612` 字节
- 转录文本：`/home/alexey/.cache/youtube_transcripts/sHQaeVm5hT8.txt`（SHA-256 为 `26c7964e50743faae5ad39803a1f55cfac4054253e726bdd53d427b88ed51f06`）
- 临时审查记录：`/home/alexey/git/.tmp/workshop-processing/ml-2026-serverless-kubernetes/serverless/AUDIT.md`
- 独立复核：`/home/alexey/git/.tmp/workshop-processing/ml-2026-serverless-kubernetes/INDEPENDENT-REVIEW.md`

Lambda 源帧取自 `00:17:07`，文件为 `s02-lambda-prediction.png`，SHA-256 为 `21e86b4709fc57b3073f614737df3b297eaa95a6f7f3ce793fb319e860d07cfc`。局部裁剪参数为 `(x=0, y=70, width=640, height=245)`，SHA-256 为 `ac572b7c5151270c3d47c07774044be1cdd7862313dea8232b1fa6debce43afb`。原帧和裁剪图均提供给 imagegen。生成图片的 SHA-256 为 `85ecab48466ebca2ba1a2e395a223864aaaae4d91fe203457c4529e689b90884`，文件为 `images/aws-lambda-invocation-prediction-imagegen.jpg`。

ONNX 源帧取自 `00:52:15`，文件为 `s09-onnx-framework-diagram.png`，SHA-256 为 `b865b3d7d80bf314bb94ea5cd2ff3840a0760afff6796e9ffbdeaeafd90126fe`。局部裁剪参数为 `(x=350, y=100, width=270, height=190)`，SHA-256 为 `fce33e375c4b9710da95e21a38b14ac9d6c5bcc5f3c9a2202479a14558e6cb1c`。原帧和裁剪图作为背景资料提供给 imagegen。裁剪图展示的是 Google 搜索结果页和 ONNX 知识面板，无法作为框架流程图的原图。因此，发布的示意图明确标为根据提示词直接生成的概念图。生成图片的 SHA-256 为 `ff97513fcfbc8a569eceb31ce6b430e3bb052775a84542c14ea25c93ca381a28`，文件为 `images/onnx-framework-interoperability-imagegen.jpg`。

两张图的生成要求相同：移除讲师和摄像头画面、Zoom、浏览器和编辑器外框、光标、账户与工作区标识、具体代码、URL、数字和临时界面。仅保留工作坊 README 和已审查素材支持的稳定概念。imagegen 输出带有自身的 C2PA 生成声明。以上输出哈希为仓库文件的校验值。

## 候选画面登记

评分包括教学贡献、相关性、可读性、互补性、持久性和无障碍性六项，每项 0～2 分。原始帧须先通过来源与画面整洁度检查，才可作为重新生成图片的依据。

| 编号 | 时间戳 | 原始画面 | 原图结论 | 发布方式 |
| --- | --- | --- | --- | --- |
| S01 | `00:14:53` | Lambda 起始代码和测试事件选择器 | 不采用。包含临时界面及精确代码 | 无 |
| S02 | `00:17:07` | Lambda 编辑器和 JSON 预测响应，原图评分 `4/12` | 不用作截图。含精确代码、数值及叠层 | 保留概念流程，`aws-lambda-invocation-prediction-imagegen.jpg` 通过独立复核 |
| S03–S08 | `00:25:14`–`00:47:58` | Dockerfile、ECR 命令、Lambda 控制台、冷启动和热启动状态 | 不采用。含具体代码、命令、数值或临时界面 | 仅保留 README 正文与代码 |
| S09 | `00:52:15` | Google 结果页及 ONNX 知识面板，初选裁剪候选 | 不采用裁剪图。网页面板太小且先前描述有误 | 仅保留单独按提示词生成的 ONNX 概念图，来源更正见上文 |
| S10–S15 | `00:59:04`–`01:26:55` | 转换代码和日志、输入图片、预测值和表格 | 不采用。需精确呈现内容且含叠层 | 仅保留 README 正文与代码 |
| S16 | `01:28:44` | GitHub 中 `keras_image_helper` 的代码视图，含讲师和 Zoom 叠层 | 不采用代码截图。已更正先前的审查标签 | 仅保留 README 正文与代码 |

## 独立复核结果

- Lambda 概念图**通过**。在课程页面宽度下仍然清晰，源素材与 README 均支持图中内容，没有人脸、摄像头、Zoom、浏览器或编辑器叠层。
- ONNX 概念图**更正来源后通过**。README 中的 Keras/PyTorch → ONNX → ONNX Runtime 流程支持图中内容。不得将其描述为对 S09 的逐项重绘。
- S09 原始裁剪图**未通过**，未发布。
- Kubernetes 工作坊不配图。独立复核人员确认应直接使用 YAML、命令、JSON 和状态表。

未采用的原始帧留在版本控制忽略的临时存储区内，供追溯使用，均未列入最终课程素材。
