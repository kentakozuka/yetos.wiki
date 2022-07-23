## CPUアーキテクチャ

- 基本的にはdocker pullで自分のマシンのCPUアーキテクチャに合わせたイメージを取ってきて実行する
- 自分のマシンのCPUアーキテクチャ用のイメージがない場合は、Docker Desktop for MacでもColimaでもQEMUを介して実行する。だから遅い。

`mcr.microsoft.com/vscode/devcontainers/base:ubuntu-20.0` がarm64に対応していない


buildxプラグインを入れる

```sh
ARCH=arm64
VERSION=v0.8.2
curl -LO https://github.com/docker/buildx/releases/download/${VERSION}/buildx-${VERSION}.darwin-${ARCH}
mkdir -p ~/.docker/cli-plugins
mv buildx-${VERSION}.darwin-${ARCH} ~/.docker/cli-plugins/docker-buildx
chmod +x ~/.docker/cli-plugins/docker-buildx
docker buildx version
```