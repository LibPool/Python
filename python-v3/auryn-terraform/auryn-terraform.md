# auryn-terraform

> 标签: Python

## 简介

Terraform/OpenTofu plugin for Auryn and the cloud-topology producer of the deployment & infrastructure tier (ADR 0007). Parses HCL (.tf) into Resource nodes (resource/module/data) and DEPENDS_ON edges from interpolation refs, plus the seams: a container image RUNS_IMAGE the shared Image hub, rds -> Database, aws_ecr_repository -> Registry (PROVISIONS). A deploy-terraform enrichment runs the shared image lifecycle. Composes with docker/compose/k8s onto the same hub. Depends on auryn-core + python-hcl2.

## 官网

- 官网：https://pypi.org/project/auryn-terraform/
- PyPI 项目页：https://pypi.org/project/auryn-terraform/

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
- 共 41 个版本，完整清单见 PyPI。

## 获取地址

- pip 安装：`pip install auryn-terraform`
- 下载页面：https://pypi.org/project/auryn-terraform/#files
- 运行要求：Python >=3.12
