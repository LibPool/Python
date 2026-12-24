# auryn-kustomize

> 标签: Python

## 简介

Kustomize plugin for Auryn (deployment & infrastructure tier, ADR 0007). Render-free: parses kustomization.yaml into a Resource (overlay/base) that RUNS_IMAGE the shared Image hub for each ref its images: transformer sets (newName/newTag/digest), and DEPENDS_ON the base kustomizations it layers on (resources/bases/components). A deploy-kustomize enrichment runs the shared image lifecycle. Composes with docker/compose/k8s/terraform/helm onto the same hub. Depends on auryn-core and PyYAML.

## 官网

- 官网：https://pypi.org/project/auryn-kustomize/
- PyPI 项目页：https://pypi.org/project/auryn-kustomize/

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

- pip 安装：`pip install auryn-kustomize`
- 下载页面：https://pypi.org/project/auryn-kustomize/#files
- 运行要求：Python >=3.12
