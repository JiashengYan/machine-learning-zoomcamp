# 无服务器部署课程的界面截图移除依据

本文记录提交 `bc153ae` 之后对 AWS 控制台截图的处理决定。审查时将原始 JPG、局部裁剪图与已有的 `*-crisp.png` 一并比对。前两批记录移除的图片，这些旧 PNG 只是局部裁剪图的放大版，并未经过 imagegen 重绘。第三批单独记录 API Gateway 的五张成功重绘图。

判断标准很严格。只有原生 Markdown 无法清楚表达有用的教学信息时，才保留图片。只有 imagegen 能准确保留所有可见事实和标签时，才重新生成。AWS 控制台的精确截图包含密集的界面文字、控件和特定版本的布局，很难保证重绘准确。因此移除这类引用，把教学信息保留在正文和代码块中。

## 第一批：创建 Lambda 函数

以下四张图已从 `06-creating-lambda.md` 移除。讲义已经用文字和代码保留了容器镜像选项、镜像摘要、`x86_64` 架构、超时错误、`1024 MB` 内存、`30` 秒超时、热启动耗时和 `270 MB` 峰值内存。

| 引用图 | 源 JPG SHA-256 | 局部裁剪图 SHA-256 | 原有 PNG SHA-256 | 处理结论 |
| --- | --- | --- | --- | --- |
| `06-creating-lambda-03-create-function-crisp.jpg` | `750fc72373e39fbef9759b62cb525f3c07138118439267976c05d9608f4a0c84` | `169aafd044a9d0afd3256ac472021d15cf423623fdc96126f47e16ba15c95243` | `40de78332726026d30b7df1d1a7140f7244bc1fe7286c5853f1ab1eb4b126014` | 移除。控制台细节无法可靠重绘。 |
| `06-creating-lambda-04-timeout-error-crisp.jpg` | `b6cbeb111b43551ac8913d35f3851f1f9434207d8df2016efadc8c165a7b0399` | `917a14c9a36e34edebd8abf077d81364570fdf905f7ebbe048f98f20970975bf` | `83f7d1cab61324ec69a78a2e458d51d755c29ee6d0d105dbcc18bc099f06f955` | 移除。超时信息已有文字记录。 |
| `06-creating-lambda-05-configure-timeout-memory-crisp.jpg` | `cfabca229dad38d9a6b553f3819fc4ccaca2ba25ef72dd92fa17ccc41d3ce66e` | `e0957f65c9ff60c172df10ec1cbb9c9af7161e7afdec708e47178c9fac3e8ee8` | `9f1bee6d951ea1ddd87edcf46803052994caaa2b094e6c7893816245cfa040c4` | 移除。正文已列出配置。 |
| `06-creating-lambda-06-test-success-crisp.jpg` | `42c58849fd7d2b96930396c525116482c8bb50dd2c535ef6293e79cac7079c4f` | `e9d7708d971bfcb42fb058d68b8db6aed675e1edea50c2990a331b82a106f80f` | `470a8ec40635cf9f67b9e9adf6edd55335e1124e567137e615909fdc8121401d` | 移除。正文已记录热启动数据。 |

## 第二批：AWS Lambda 操作演示

以下五张图已从 `02-aws-lambda.md` 移除。课程正文和代码已涵盖 Lambda 的服务特点、函数名、运行时、架构、部署后返回 `PONG` 的行为、打印的事件、裤子分类响应以及 API Gateway 触发器示例。

| 引用图 | 源 JPG SHA-256 | 局部裁剪图 SHA-256 | 原有 PNG SHA-256 | 处理结论 |
| --- | --- | --- | --- | --- |
| `02-aws-lambda-01-search-lambda-crisp.jpg` | `b05e2924bc92490eb20e9aebb61d513eed541a3c2a4fdd330ac138cb788bfc7d` | `4ab0fba26c4ce4b42ce5d1b0d44e56bb1d1b3e3a89432006566ee209ed4bdd72` | `86c65e458317da8e04616f3b493e67e1dd74e85ecfe00d0aa0bedfb00c5557d2` | 移除。正文已说明搜索界面展示的服务特点。 |
| `02-aws-lambda-02-create-function-crisp.jpg` | `7d4a6c3b80d921719665f022434311e929b8757d744d391d355cf7d9c5877e58` | `7f13bb06237b6b4f590408796de9e326b843b34060ff340fdeec201826f907e3` | `00be660245930f05ab8e62cad24ef89853ab33ad3e6867420230eb59000456a8` | 移除。名称、运行时和架构已写入正文。 |
| `02-aws-lambda-04-test-pong-response-crisp.jpg` | `d2291c249b53df8719ac6c635dea101d6ff0d067c5eac6aa9b22bc027acc4735` | `f9d54f44aceaded08fbb642f2b6e85960d41a5b249eb0ba1fbfd1f68d1f290a0` | `bd247661b605cd8887c3dc80374225f6496c31448bd9d1d4886d6f07aac8b6cb` | 移除。正文和代码已展示 `PONG` 与事件日志。 |
| `02-aws-lambda-05-pants-response-crisp.jpg` | `f0c906ed44329d99b7ddd9ce7113e835b40a733e33cf0d666aaa5a4a0d743fe0` | `b7dedabfba5acbc82bd19afa83405030fe720b142363f0fb700ce2ec0740919e` | `3d13a23ce712d1a71fd14442d374c78c82af991fc0c9aa5f73f851dfe5962248` | 移除。响应已改用 JSON 代码块展示。 |
| `02-aws-lambda-08-invite-link-function-crisp.jpg` | `541e02cd68547799fc4ff86d1b97a3670ed634970edb079a1e17413b34936796` | `f15dd32b8d93d0deb2ab84d9071aeede866f29c9ca2f7be01ede8bb69e28c442` | `8fde69edfc1fa83d7824db595d2c3ba15275ea9e546ab8d50cad36278495a7b6` | 移除。正文已说明重定向和 API Gateway 触发器。 |

## 第三批：API Gateway 重绘图

审查人员将 `07-api-gateway.md` 中保留的五张图与原始 JPG 和局部裁剪图逐一核对。原始素材均含摄像头小窗或低分辨率控制台画面。测试 imagegen 时同时提供两种输入，以裁剪区域的教学内容为准。五张重绘图均保留了课程事实，并去掉了摄像头小窗、浏览器外框和无法确定的请求 ID 及时间戳。它们均由重新绘制生成，未采用放大或锐化截图的方式，且带有标识 OpenAI 图像生成服务的 C2PA 元数据。

编号 04 和 05 的原始文件名与内容相反。`07-api-gateway-04-method-test.jpg` 实际包含响应和日志，`07-api-gateway-05-test-response.jpg` 实际包含方法测试页。裁剪图与课程引用配对正确，因此以裁剪图为这两张重绘图的依据。表中同时记录了存档 JPG 的实际字节和语义上对应的源图。此次修正记录没有改变编号 02、04 或 05 的任何可见像素。

“存档原图 JPG”指重绘时实际与引用配对的文件。“内容对应原图 JPG”指界面内容与课程含义相符的文件。编号 04 和 05 在这两列有意交叉引用，各哈希值均为所列文件的准确 SHA-256 值。

| 引用图 | 存档原图 JPG (SHA-256) | 内容对应原图 JPG (SHA-256) | 局部裁剪图 (SHA-256) | Imagegen PNG (SHA-256) | 处理结论 |
| --- | --- | --- | --- | --- |
| `07-api-gateway-01-create-rest-api-crisp.jpg` | `333e3a90976ff6cae69e3d73d91bab8a2e06c98f30d6680e8fb0c9581679ff45` | `333e3a90976ff6cae69e3d73d91bab8a2e06c98f30d6680e8fb0c9581679ff45` | `2edac7e09527e6443a764117513c09100a1c25341899d0ac6fb647f0aff24136` | `5155d18d1757da023ced5bddc499602d1a31ac61d230379ee3d7b33a963af462` | 保留。重绘图准确保留了 REST API 选项、Settings 表单和 Regional 端点。 |
| `07-api-gateway-02-create-resource-crisp.jpg` | `fc58b24df98f1f32621e369f6c3d9fc00e1f458247eb0199e2025a1f3021f3dc` | `fc58b24df98f1f32621e369f6c3d9fc00e1f458247eb0199e2025a1f3021f3dc` | `0e719e37ee598cbb26f356e17e1176e99009c8d3814c1c4934b96d050f8a447c` | `977d13ea4a6b038c532453be5666517722e8c1527320d59fc89b1051595a871b` | 保留。重绘图保留了 `predict` 资源、`/predict` 路径以及未勾选的代理和 CORS 选项。 |
| `07-api-gateway-04-method-test-crisp.jpg` | `07-api-gateway-04-method-test.jpg` — `810292ea5e06d780520f80d25021057be5d6fd129479135d550f19591afdb4bc` （存档内容为响应和日志） | `07-api-gateway-05-test-response.jpg` — `ec556c6addd08614104a9fe51bc8beba24f9ce715ccde45db62767d99348ee89` （方法测试页面） | `f228f9076fbf3a7f789c8eaf2f1d2c46aa7da70788fca391b71245cf6ee4bf4a` | `e5b9408059ce65f1a2947f99610752a5a382c783c2b46fc3242f1a927d46ce8b` | 保留。配对正确的裁剪图和重绘图保留了 `POST /predict`、测试表单及准确的裤子图片请求正文。存档 JPG 的命名问题见上文。 |
| `07-api-gateway-05-test-response-crisp.jpg` | `07-api-gateway-05-test-response.jpg` — `ec556c6addd08614104a9fe51bc8beba24f9ce715ccde45db62767d99348ee89` （存档内容为方法测试页面） | `07-api-gateway-04-method-test.jpg` — `810292ea5e06d780520f80d25021057be5d6fd129479135d550f19591afdb4bc` （响应和日志页面） | `2e4ae52f141d77fcd5c854989fc0e9de3f979613d3fa9cba0c9c7c0ddbbcfbc2` | `17427b85e7adcd37341c5f46d2d48bfef8e71e4092fd85f6edbcdbbcdd927fef` | 保留。裁剪图与重绘图保留了 10 项得分、最高分 `pants`、响应头和 `/predict` 日志。存档 JPG 的命名问题见上文。 |
| `07-api-gateway-06-deploy-stage-crisp.jpg` | `c23a55f392f3132ffef54866385b6903afc2c17f327d477654d70c2c4ae84435` | `c23a55f392f3132ffef54866385b6903afc2c17f327d477654d70c2c4ae84435` | `248c24a19e1f22cb52652b5b9f987291ef9bbc25a389e69cf88db6bd662f6ded` | `aa1c6781eacad1fb1117d9533da35ec9e263f564ed123f1bdfdce6b4f4ae9f8c` | 保留。结合原始 JPG 和局部裁剪图重新生成，删除 `Deploy API` 旁的橙色光标和高亮，保留阶段表单及名称 `test`。已检查原始尺寸 `1561×1008` 和 608 像素宽的 `608×393` 版本。 |
