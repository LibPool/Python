# auryn-k8s

> 标签: Python

## 简介

Kubernetes-manifest plugin for Auryn (deployment & infrastructure tier, ADR 0007). Parses k8s manifests into Service (workload) nodes that RUNS_IMAGE the shared Image hub, and Ingress route nodes. A `deploy-k8s` enrichment keys each Ingress route to the HTTP seam's route-keyed APIEndpoint: the Ingress ROUTES to it and the backing workload SERVES it, so an external URL reaches its handler. Composes with auryn-docker/auryn-compose onto the same hub. Depends on auryn-core and PyYAML.

## 官网

- 官网：https://pypi.org/project/auryn-k8s/
- PyPI 项目页：https://pypi.org/project/auryn-k8s/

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

- pip 安装：`pip install auryn-k8s`
- 下载页面：https://pypi.org/project/auryn-k8s/#files
- 运行要求：Python >=3.12
