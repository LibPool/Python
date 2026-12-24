# auryn-helm

> 标签: Python

## 简介

Helm-chart plugin for Auryn (deployment & infrastructure tier, ADR 0007). Render-free static parse: Chart.yaml + values.yaml become a Resource (the chart/release) that DEPENDS_ON its chart dependencies (in-repo chart else a placeholder), RUNS_IMAGE the shared Image hub for each values.yaml image, and MOUNTS the chart's notable ConfigValues. A deploy-helm enrichment runs the shared image lifecycle. Composes with docker/compose/k8s/terraform onto the same hub. Depends on auryn-core and PyYAML.

## 官网

- 官网：https://pypi.org/project/auryn-helm/
- PyPI 项目页：https://pypi.org/project/auryn-helm/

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

- pip 安装：`pip install auryn-helm`
- 下载页面：https://pypi.org/project/auryn-helm/#files
- 运行要求：Python >=3.12
