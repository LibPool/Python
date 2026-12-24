# longcall

> 标签: Python

## 简介

Fix MCP tool calls that time out ("MCP error -32001: Request timed out", Claude Desktop's 4-minute limit): a proxy for any stdio or remote (Streamable HTTP) MCP server that answers slow calls with a job id and lets the model fetch the result later, or cancels them with an error the model can read, with per-tool timeouts

## 官网

- 官网：https://github.com/srikrishnaL/kitforge/tree/main/packages/longcall
- 源码仓库：https://github.com/srikrishnaL/kitforge
- PyPI 项目页：https://pypi.org/project/longcall/

## 历史版本号

- 当前版本：0.2.0

- 0.1.0
- 0.2.0

## 获取地址

- pip 安装：`pip install longcall`
- 下载页面：https://pypi.org/project/longcall/#files
- 运行要求：Python >=3.9
