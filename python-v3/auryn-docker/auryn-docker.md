# auryn-docker

> 标签: Python

## 简介

Dockerfile plugin for Auryn and the first producer of the deployment & infrastructure tier (ADR 0007). A dependency-free Dockerfile parser emits BuildStage nodes, the shared image-keyed `Image` hub (the FROM chain, as resolved:false placeholders) and multi-stage COPY --from edges; a `deploy` enrichment links build stages to the code they package (PACKAGES), recomputes image `resolved` and GCs orphan images. Compose/k8s/Helm/Terraform producers join onto the hub. Depends only on auryn-core.

## 官网

- 官网：https://pypi.org/project/auryn-docker/
- PyPI 项目页：https://pypi.org/project/auryn-docker/

## 历史版本号

- 当前版本：1.9.5

- 1.7.0
- 1.8.0
- 1.8.1
- 1.8.2
- 1.8.3
- 1.8.4
- 1.9.0
- 1.9.1
- 1.9.2
- 1.9.3
- 1.9.4
- 1.9.5
- 共 43 个版本，完整清单见 PyPI。

## 获取地址

- pip 安装：`pip install auryn-docker`
- 下载页面：https://pypi.org/project/auryn-docker/#files
- 运行要求：Python >=3.12
