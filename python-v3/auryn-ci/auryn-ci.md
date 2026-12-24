# auryn-ci

> 标签: Python

## 简介

CI plugin for Auryn (deployment & infrastructure tier, ADR 0007). Parses GitHub Actions workflows (.github/workflows/*.yml) into a Resource (the pipeline) that BUILDS_IMAGE the shared Image hub for each image its steps build or push (docker/build-push-action tags, docker build -t / docker push). That edge flips a hub image resolved/internal, closing the build->image->run loop the docker producer defers to CI. A deploy-ci enrichment runs the shared image lifecycle. Depends on auryn-core and PyYAML.

## 官网

- 官网：https://pypi.org/project/auryn-ci/
- PyPI 项目页：https://pypi.org/project/auryn-ci/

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
- 共 42 个版本，完整清单见 PyPI。

## 获取地址

- pip 安装：`pip install auryn-ci`
- 下载页面：https://pypi.org/project/auryn-ci/#files
- 运行要求：Python >=3.12
