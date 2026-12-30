<h1 align="center">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/flowllm-ai.svg" width="460" alt="FlowLLM-AI">
</h1>

<p align="center">
  <a href="https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md"><img src="https://img.shields.io/badge/runtime-reme--app-008c80?logo=python&amp;logoColor=white" alt="Python runtime reme-app"></a>
  <a href="https://pypi.org/project/axonx/"><img src="https://img.shields.io/pypi/v/axonx?label=AxonX&amp;logo=pypi&amp;logoColor=white&amp;color=6048c8" alt="AxonX on PyPI"></a>
  <a href="https://pypi.org/project/flowllm/"><img src="https://img.shields.io/pypi/v/flowllm?label=FlowLLM&amp;logo=pypi&amp;logoColor=white&amp;color=0969da" alt="FlowLLM on PyPI"></a>
  <a href="https://pypi.org/project/finance-mcp/"><img src="https://img.shields.io/pypi/v/finance-mcp?label=Finance%20MCP&amp;logo=pypi&amp;logoColor=white&amp;color=008575" alt="Finance MCP on PyPI"></a>
  <br>
  <a href="https://flowllm-ai.github.io/zh/"><img src="https://img.shields.io/badge/Website-FlowLLM--AI-176cce?logo=githubpages&amp;logoColor=white" alt="Website"></a>
  <a href="https://flowllm-ai.github.io/zh/#examples"><img src="https://img.shields.io/badge/Examples-Interactive-6850c7" alt="Try the examples"></a>
  <a href="https://flowllm-ai.github.io/zh/#projects"><img src="https://img.shields.io/badge/Docs-Quick%20start-008577" alt="Project guides"></a>
  <a href="https://github.com/FlowLLM-AI"><img src="https://img.shields.io/badge/English-Read-2876c7" alt="English"></a>
  <a href="https://github.com/FlowLLM-AI/.github/blob/main/profile/README_ZH.md"><img src="https://img.shields.io/badge/Chinese-Read-e67e22" alt="简体中文"></a>
</p>

<p align="center">
  <strong>三个基于 <a href="https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md">reme-app</a> 构建的 Python 开源项目</strong>
</p>

## 💡 FlowLLM-AI 是什么？

让智能体比较两个投资组合，结果出现了差异。要核对它的结论，得弄清楚三件事。**当时能看到哪些数据？调用了哪段代码？两次回测之间，究竟改了什么？**

FlowLLM-AI 为智能体应用开发和可复现的金融研究提供开源 Python 工具。三个项目都直接使用 ReMe 仓库中的应用运行时 [`reme-app`](https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md)。

- **[AxonX](https://github.com/FlowLLM-AI/AxonX)** 让你在股票排名固定的情况下比较不同组合。在只读 Studio 中，可以从回测结果追溯特征提取、模型训练、预测打分和股票排名。
- **[FlowLLM](https://github.com/FlowLLM-AI/flowllm)** 是用于开发智能体应用的轻量级 Python 框架。定义一次作业，即可通过命令行、HTTP、MCP 或 Python SDK 调用。
- **[Finance MCP](https://github.com/FlowLLM-AI/finance-mcp)** 把行情、新闻和财经日历保存到本地。既能查询某个时间点之前收到的记录，也能检查哪些时间段缺少数据。

<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-mobile.svg">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-projects.svg" width="100%" alt="AxonX 比较投资组合，FlowLLM 把 Python 作业开放给不同客户端，Finance MCP 回放历史新闻。三个项目都使用 reme-app。">
</picture>

## 🧭 从哪里开始？

打开[官网的交互示例](https://flowllm-ai.github.io/zh/#examples)，用浏览器体验三个项目。示例使用模拟数据，无需注册账号、配置密钥或安装 Python。

| 我想做什么 | 直接体验 | 深入了解 |
| --- | --- | --- |
| 保持股票排名不变，比较不同持仓数量 | [切换 Top N](https://flowllm-ai.github.io/zh/#axonx) | [在 Studio 检查账户](https://flowllm-ai.github.io/AxonX/zh/getting-started/studio) |
| 把 Python 函数做成智能体可调用的工具 | [切换四种客户端](https://flowllm-ai.github.io/zh/#flowllm) | [开发第一个应用](https://flowllm-ai.github.io/flowllm/zh/developers/first-app/) |
| 查询新闻更正之前能看到的内容 | [拖动回放时间轴](https://flowllm-ai.github.io/zh/#finance-mcp) | [离线回放一条快讯](https://flowllm-ai.github.io/finance-mcp/docs/zh/replay/) |
| 用本地行情档案复现回测 | [跟着三步教程操作](https://flowllm-ai.github.io/zh/#walkthrough) | [检查七张行情输入表](https://flowllm-ai.github.io/AxonX/zh/research/tushare) |

## 🚀 快速开始

选一个项目，在独立的 Python 环境中安装。顶部徽章显示的是 PyPI 已发布版本，下方示例按当前源码编写。

| 项目 | Python | 从 PyPI 安装 | 从源码安装 |
| --- | --- | --- | --- |
| AxonX | 3.12+ | `pip install axonx` | [构建 Studio 并安装 AxonX](https://flowllm-ai.github.io/AxonX/zh/getting-started/quickstart) |
| FlowLLM | 3.11+ | `pip install flowllm` | [安装 FlowDemo 和 News 插件](https://flowllm-ai.github.io/flowllm/zh/start/quickstart/) |
| Finance MCP | 3.11+ | `pip install finance-mcp` | [搭建本地档案库](https://flowllm-ai.github.io/finance-mcp/docs/zh/quickstart/) |

### AxonX · 持有 5 只、10 只还是 20 只股票？

要运行 [A158 示例](https://flowllm-ai.github.io/AxonX/zh/research/workflow)，请先**从源码安装**。[实战教程](https://flowllm-ai.github.io/zh/#walkthrough)会生成 24 只模拟股票在 110 个工作日的行情。三个组合共用同一个模型给出的排名。

| 全市场股票池 | Top 5 | Top 10 | Top 20 |
| --- | ---: | ---: | ---: |
| 25 个交易日后的期末净值 | 1.0461 | 1.0271 | 0.9762 |

这些数字来自[这次模拟回测记录](https://github.com/FlowLLM-AI/flowllm-ai.github.io/blob/main/src/a158.json)。2024 年 4 月 29 日，三个组合的净值都是 0.9995。把图表移到 4 月 30 日，就能看到曲线第一次分开。这时可以[核对当天的订单和持仓](https://flowllm-ai.github.io/AxonX/zh/research/backtest)。

### FlowLLM · 在终端运行一个作业

[FlowDemo](https://github.com/FlowLLM-AI/flowllm/blob/main/examples/README_ZH.md) 随源码提供。下面的命令直接在本地运行问候作业，无需启动服务。

```sh
git clone https://github.com/FlowLLM-AI/flowllm.git
cd flowllm
python -m pip install -e . -e ./examples
flowdemo run greet name=Lin language=en
```

终端会输出 **Hello, Lin!** 把 `language=en` 改为 `language=zh`，同一个作业就会返回 **你好，Lin！** 可以从[请求模型](https://github.com/FlowLLM-AI/flowllm/blob/main/examples/flowdemo/plugins/greeting/schema/greet.py)追到[执行步骤](https://github.com/FlowLLM-AI/flowllm/blob/main/examples/flowdemo/plugins/greeting/steps/greetings.py)，再试试[让智能体调用它](https://flowllm-ai.github.io/flowllm/zh/guide/agents/)。

### Finance MCP · 回到 10:05，看看当时的新闻

安装后，执行下面的命令即可列出新闻源和本地采集记录。这个命令不会访问数据供应商。

```sh
finance-mcp run news_catalog
```

[离线回放示例](https://flowllm-ai.github.io/finance-mcp/docs/zh/replay/)把两条新闻 ID 相同的模拟记录写进临时档案库。档案库在 **10:03** 收到原文，**10:09** 收到更正。

| 查询截止时间 | 10:02 | 10:05 | 10:10 |
| --- | --- | --- | --- |
| `news_read` 能返回的内容 | `insufficient_history` | 原文 | 更正后的版本 |

换成自己的档案库后，还可以[追踪后续更正](https://flowllm-ai.github.io/finance-mcp/docs/zh/lifecycle/)，或[配置定时下载](https://flowllm-ai.github.io/finance-mcp/docs/zh/downloads/)。

## 🧩 三个项目如何配合？

[Python 运行时](https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md)负责执行作业和管理共享组件。每个应用自己选择加载哪些插件。可以直接对比 [AxonX](https://github.com/FlowLLM-AI/AxonX/blob/main/axonx/builtin/config/default.yaml)、[FlowLLM](https://github.com/FlowLLM-AI/flowllm/blob/main/flowllm/builtin/config/default.yaml) 和 [Finance MCP](https://github.com/FlowLLM-AI/finance-mcp/blob/main/finance_mcp/builtin/config/default.yaml) 的默认配置。

**Finance MCP 和 AxonX 还共用行情数据格式。** 用 Finance MCP 归档 [Tushare 行情](https://flowllm-ai.github.io/finance-mcp/docs/zh/tushare/catalog/)，把 `AXON_MARKET_ROOT` 指向[已发布的本地快照](https://flowllm-ai.github.io/AxonX/zh/research/tushare)。调整持仓数量时，AxonX 可以直接复用这份快照和已保存的股票排名。

## 🛠️ 开发与贡献

| 项目 | 扩展功能 | 参与贡献 |
| --- | --- | --- |
| AxonX | [编写任务插件](https://flowllm-ai.github.io/AxonX/zh/plugins/management) | [搭建开发环境](https://github.com/FlowLLM-AI/AxonX/blob/main/CONTRIBUTING_ZH.md) |
| FlowLLM | [打包可复用的插件](https://flowllm-ai.github.io/flowllm/zh/developers/plugins/) | [搭建开发环境](https://github.com/FlowLLM-AI/flowllm/blob/main/CONTRIBUTING_ZH.md) |
| Finance MCP | [从 Python 查询档案库](https://flowllm-ai.github.io/finance-mcp/docs/zh/api/) | [搭建开发环境](https://github.com/FlowLLM-AI/finance-mcp/blob/main/CONTRIBUTING_ZH.md) |
