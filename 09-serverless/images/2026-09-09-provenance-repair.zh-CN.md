# 无服务器部署课程图片来源记录修复（2026-09-09）

严格的图片审查共涉及第 8、9 章的 56 处有效图片引用，其中第 9 章有 12 处。本文记录本章因来源证据不足而暂未通过的 7 处。修复前，第 9 章为 `12 = 7 处待处理 + 5 处通过`，两章合计 `56 = 35 处待处理 + 21 处通过`。本章已通过的五张图片逐字节保持不变，API Gateway 的相关依据仍见 `2026-09-08-ui-screenshot-removal-evidence.md`。

修复后，第 9 章为 `12 = 0 处待处理 + 12 处通过`，两章合计 `56 = 0 处待处理 + 56 处通过`。此前待处理的 35 处引用均已通过。

## 方法

四张有原图依据的概念重绘图均使用以下流程：

```text
original 592x360 JPG -> bounded native crop JPG -> imagegen PNG
```

`2026-09-09-provenance-crops.sh` 记录了仅裁剪的操作。只使用 `-crop` 和 `+repage`，不缩放、不用 Lanczos 重采样、不锐化，也不将旧 PNG 作为输入。每次调用 imagegen 时同时提供原始 JPG 与裁剪图。重新生成的 PNG 带有 imagegen 的 C2PA 标记（`jumdc2pa`）。审查覆盖原始尺寸和模拟 608 像素宽两种显示效果。

## 四张由 imagegen 重新生成的图片

| 当前使用的图片 | 来源链 | 执行标识 |
|---|---|---|
| `01-intro-01-clothes-classification-use-case-imagegen.jpg` | 对应原始 JPG + `...-imagegen-crop.jpg` | `exec-e37dd471-2981-44ac-86bf-58bc36afc966` |
| `01-intro-02-aws-lambda-deployment-imagegen.jpg` | 对应原始 JPG + `...-imagegen-crop.jpg` | `exec-e1cd9e1f-c0a0-4dae-b647-4ecdda7084eb` |
| `01-intro-03-lambda-uses-tf-lite-imagegen.jpg` | 对应原始 JPG + `...-imagegen-crop.jpg` | `exec-c1d070ff-85d5-4dd2-ad8e-9995880fb153` |
| `02-aws-lambda-07-serverless-vs-serverful-imagegen.jpg` | 对应原始 JPG + `...-imagegen-crop.jpg` | `exec-897ed361-6a2c-4072-ad9d-837aec75968b` |

重绘图保留了概览、Lambda 和 TF Lite 标签、箭头、服装图标与 AWS Lambda 图表，去除了讲师、人脸、摄像头画面、浏览器与编辑器外框、光标、播放控件、选区、录制界面、仪表叠层、页码和黑边。

## 一张按原始代码精确渲染的图片

`03-tensorflow-lite-02-03-predictions-to-tflite-crisp.jpg` 从仓库中的 `2026-09-09-tflite-artifact.svg` 渲染生成，未使用 imagegen 或缩放截图。保留了两张原始尺寸裁剪图作为依据。

- `03-tensorflow-lite-02-keras-predictions-native-crop.jpg`，裁剪参数 `500x330+0+30`，提供 `preds = model.predict(X)` 的准确输出与全部 10 个 float32 得分，包括 `9.887159`。
- `03-tensorflow-lite-03-convert-to-tflite-native-crop.jpg`，裁剪参数 `500x330+0+30`，提供转换器和写入 `clothing-model.tflite` 的准确代码。

SVG 将代码和数值排在清晰、界限明确的区域内，去除了浏览器、编辑器、光标、播放、选区、摄像头叠层和临时警告。裁剪脚本从 SVG 直接生成 1600 × 900 的 PNG，无需缩放。

## 两张保留原样的 imagegen 直接生成图

第 9 章没有与这两张图同名的源 JPG。现有图片由提示词直接生成，画面干净且有 C2PA 证据，因此只检查了原始尺寸和模拟 608 像素宽的效果，没有虚构源素材重新生成。

| 当前使用的图片 | 依据 |
|---|---|
| `09-explore-more-01-serverless-models-imagegen.jpg` | 未改动; 1672x941; C2PA `jumdc2pa`; 无干扰元素的无服务器模型示意图 |
| `updates-01-runtime-compatibility-imagegen.jpg` | 未改动; 1672x941; C2PA `jumdc2pa`; 无干扰元素的运行时兼容性示意图 |

## 已通过审查的图片核对字段

以下字段仅供独立复核。第 9 章图片、SVG、源 JPG 和裁剪图均未修改。下列每个输出文件与 `db44278` 版本逐字节一致，尺寸和字节数均取自原文件。

| 当前使用的图片 | 原图 SHA-256、尺寸、字节数 | 裁剪图 SHA-256、尺寸、字节数 | 输出图 SHA-256、尺寸、字节数 | 输出一致性 / C2PA |
|---|---|---|---|---|
| `01-intro-01-clothes-classification-use-case-imagegen.jpg` | `34b622cac0f9520c8eb630c501c44a14edd400850d48b1c056ce15322be908f5`; `592x360`; `20567` | `dc558752d1cd58aa899b59ce13321010de5ac931773df584f0704d4842519d4c`; `478x315`; `20187` | `9d749daf6e02f2222bbf7f60fc33d5f00998cfec192000cf8c58090298588ea6`; `1545x1018`; `1002669` | `db44278 cmp=PASS`; `urn:c2pa:3ea44b41-3436-44b8-ba49-c3bc1397df9e` |
| `01-intro-02-aws-lambda-deployment-imagegen.jpg` | `a89283d03a6b4cba0554d9caa018ff9e7d69a8ff529684824cec011252e337b9`; `592x360`; `31174` | `de217321c715cb5f2004e93c18c1b81bf949901264690a3418e94411726f0cd9`; `478x315`; `31442` | `d488a9bfb50460b2db7cd3c5bf1c8db2bb16efa7b0ac427368b4c6de28abea04`; `1545x1018`; `1212209` | `db44278 cmp=PASS`; `urn:c2pa:b0d3fb74-9272-4c3f-90fc-d2a99e2d2adf` |
| `01-intro-03-lambda-uses-tf-lite-imagegen.jpg` | `5bfc43a94f14b84d96dc788a34c5bd55b91c33b319b5d5ccb5ece5fe79a51d3b`; `592x360`; `31744` | `c7e7e15c64a47675234a6f4982e503db301b09c57e627b32a6a6e52329cc8e95`; `478x315`; `31464` | `aed109bba163f9e830a396eafabf1b88ad3f4c0981a13a561c5b7cd7ad0d1129`; `1609x977`; `1185783` | `db44278 cmp=PASS`; `urn:c2pa:42d523e6-98eb-48a6-a879-ba499e333a41` |
| `02-aws-lambda-07-serverless-vs-serverful-imagegen.jpg` | `9cbda461b2f5cc65a235dfb2f5d3936246283e85fe323d443a43214a84e227b7`; `592x360`; `20552` | `7fa2ae28b15dbbcb962778dab1a34ac4523deb35860e7fc3c19a419399b51119`; `478x315`; `19009` | `24557d2f3ce691c5a40b06116fdc0b24e5517d219397775566208e266a6b9336`; `1545x1018`; `1007975` | `db44278 cmp=PASS`; `urn:c2pa:4bd2abc9-965c-4fbf-9f41-cea3c358de0e` |
| `03-tensorflow-lite-02-03-predictions-to-tflite-crisp.jpg` | `2026-09-09-tflite-artifact.svg` — `d03f2eff843c494794334942760af739bffbd0b16188851272c5e2a4bfa80cf3`; `1600x900`; `2718` | `03-tensorflow-lite-02-keras-predictions-native-crop.jpg` — `306e9b1e734c51cfcc3aa5f9b68777860c3956c7641401f7ac61479effb10da6`; `500x330`; `30945`; 另有 `03-tensorflow-lite-03-convert-to-tflite-native-crop.jpg` — `5d799a529764c873968bee13a4ef486844462efefa085ce2e8610d6df651c2dc`; `500x330`; `51264` | `acb643242c215248d29d2d0b93e9be1ef3cf74cfd2f40e94ea815b5cafe087ae`; `1600x900`; `168517` | `db44278 cmp=PASS`; 确定性 SVG 渲染，预期无 C2PA |
| `09-explore-more-01-serverless-models-imagegen.jpg` | N/A — 由提示词直接生成，无源 JPG | N/A — 无源裁剪图 | `12b6ca0ba8116d7a8cfd80bd28f5bc3c7b0447b8fffb9c9323f847ff11503330`; `1672x941`; `1259401` | `db44278 cmp=PASS`; `urn:c2pa:63662376-7839-4bb0-95b4-694ac95c7fad` |
| `updates-01-runtime-compatibility-imagegen.jpg` | N/A — 由提示词直接生成，无源 JPG | N/A — 无源裁剪图 | `0fdb45038902fc3380381267d46e42c740e2f25ba59f4e1907fcec91330468d0`; `1672x941`; `1350532` | `db44278 cmp=PASS`; `urn:c2pa:b19776f8-2263-4d32-8c7a-08a514484d37` |
