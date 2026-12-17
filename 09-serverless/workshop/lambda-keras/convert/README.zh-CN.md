# 构建并发布 TensorFlow 转 ONNX 的镜像

可以将 `COMMIT_ID` 更新为最新的提交哈希。下面的命令取前 7 位作为镜像标签，构建镜像并登录 Docker，然后分别推送带提交标签和 `latest` 标签的镜像。

```bash
# you can update it to the latest commit
COMMIT_ID=c34ac1d751427cf5d98023a21cce4c82b0cf96a1
TAG=${COMMIT_ID:0:7}

docker build \
  --build-arg COMMIT_ID=$COMMIT_ID \
  -t tensorflow-onnx-runtime:$TAG .


docker login

docker tag tensorflow-onnx-runtime:$TAG agrigorev/tensorflow-onnx-runtime:$TAG
docker push agrigorev/tensorflow-onnx-runtime:$TAG

docker tag tensorflow-onnx-runtime:$TAG agrigorev/tensorflow-onnx-runtime:latest
docker push agrigorev/tensorflow-onnx-runtime:latest
```
