## CPUアーキテクチャ

- 基本的にはdocker pullで自分のマシンのCPUアーキテクチャに合わせたイメージを取ってきて実行する
- 自分のマシンのCPUアーキテクチャ用のイメージがない場合は、Docker Desktop for MacでもColimaでもQEMUを介して実行する。だから遅い。

`mcr.microsoft.com/vscode/devcontainers/base:ubuntu-20.0` がarm64に対応していない