# auryn-compose

> 标签: Python

## 简介

Docker Compose plugin for Auryn (deployment & infrastructure tier, ADR 0007). Parses docker-compose files into Service nodes (RUNS_IMAGE the shared Image hub, DEPENDS_ON other services). A `deploy-compose` enrichment links each service that has both `build:` and `image:` to the Dockerfile stage it builds (`build.target`, else the final stage) with BUILDS_IMAGE, marking the image resolved/internal; the stages come from auryn-docker, so install both. Depends on auryn-core and PyYAML.

## 官网

- 官网：https://pypi.org/project/auryn-compose/
- PyPI 项目页：https://pypi.org/project/auryn-compose/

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

- pip 安装：`pip install auryn-compose`
- 下载页面：https://pypi.org/project/auryn-compose/#files
- 运行要求：Python >=3.12
