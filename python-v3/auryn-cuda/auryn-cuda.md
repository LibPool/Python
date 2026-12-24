# auryn-cuda

> 标签: Python

## 简介

CUDA language plugin for Auryn: a fast tree-sitter-cuda engine. CUDA is a superset of C++, so it reuses the auryn-cpp extraction engine verbatim (namespaces/classes/structs/enums/methods/fields/params, type hierarchy, templates, includes/macros, calls) and adds the CUDA-only graph signals: an `execution_space` property (`__global__`/`__device__`/`__host__`) and a LAUNCHES edge for `kernel<<<...>>>` launches. A deep libclang/nvcc pass is the planned second phase.

## 官网

- 官网：https://pypi.org/project/auryn-cuda/
- PyPI 项目页：https://pypi.org/project/auryn-cuda/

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
- 共 46 个版本，完整清单见 PyPI。

## 获取地址

- pip 安装：`pip install auryn-cuda`
- 下载页面：https://pypi.org/project/auryn-cuda/#files
- 运行要求：Python >=3.12
