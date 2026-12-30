<h1 align="center">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/flowllm-ai.svg" width="460" alt="FlowLLM-AI">
</h1>

<p align="center">
  <a href="https://github.com/agentscope-ai/ReMe/tree/main/app"><img src="https://img.shields.io/badge/runtime-reme--app-008c80?logo=python&amp;logoColor=white" alt="Python runtime reme-app"></a>
  <a href="https://pypi.org/project/axonx/"><img src="https://img.shields.io/pypi/v/axonx?label=AxonX&amp;logo=pypi&amp;logoColor=white&amp;color=6048c8" alt="AxonX on PyPI"></a>
  <a href="https://pypi.org/project/flowllm/"><img src="https://img.shields.io/pypi/v/flowllm?label=FlowLLM&amp;logo=pypi&amp;logoColor=white&amp;color=0969da" alt="FlowLLM on PyPI"></a>
  <a href="https://pypi.org/project/finance-mcp/"><img src="https://img.shields.io/pypi/v/finance-mcp?label=Finance%20MCP&amp;logo=pypi&amp;logoColor=white&amp;color=008575" alt="Finance MCP on PyPI"></a>
  <br>
  <a href="https://flowllm-ai.github.io/"><img src="https://img.shields.io/badge/Website-FlowLLM--AI-176cce?logo=githubpages&amp;logoColor=white" alt="Website"></a>
  <a href="https://flowllm-ai.github.io/#examples"><img src="https://img.shields.io/badge/Examples-Interactive-6850c7" alt="Try the examples"></a>
  <a href="https://flowllm-ai.github.io/#projects"><img src="https://img.shields.io/badge/Docs-Quick%20start-008577" alt="Project guides"></a>
  <a href="https://github.com/FlowLLM-AI"><img src="https://img.shields.io/badge/English-Read-2876c7" alt="English"></a>
  <a href="https://github.com/FlowLLM-AI/.github/blob/main/profile/README_ZH.md"><img src="https://img.shields.io/badge/Chinese-Read-e67e22" alt="简体中文"></a>
</p>

<p align="center">
  <strong>Three open-source Python projects built on <a href="https://github.com/agentscope-ai/ReMe/tree/main/app">reme-app</a></strong>
</p>

## 💡 What is FlowLLM-AI?

A research agent compares two portfolios and reports different results. To check its answer, you need to know **what data the agent could see**, **which code it ran**, and **what changed between the two runs**.

FlowLLM-AI builds Python tools for agent applications and reproducible financial research. Each project runs directly on [`reme-app`](https://github.com/agentscope-ai/ReMe/tree/main/app), the application runtime developed in the ReMe repository.

- **[AxonX](https://github.com/FlowLLM-AI/AxonX)** lets you compare portfolios using the same stock rankings. In read-only Studio, trace the backtest through feature preparation, training, prediction, and ranking.
- **[FlowLLM](https://github.com/FlowLLM-AI/flowllm)** is a lightweight framework for building agent-ready applications. Define a job once and call it through the CLI, HTTP, MCP, or the Python SDK.
- **[Finance MCP](https://github.com/FlowLLM-AI/finance-mcp)** stores prices, news, and economic calendars in a local archive. Check which records arrived before a cutoff and where data is missing.

<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-mobile.svg">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-projects.svg" width="100%" alt="AxonX compares portfolios, FlowLLM exposes Python jobs, and Finance MCP replays news. All three use reme-app.">
</picture>

## 🧭 Where should I start?

Try the [interactive examples](https://flowllm-ai.github.io/#examples) in your browser. They use sample data and need no account, API key, or Python installation.

| I want to… | Try it now | Go deeper |
| --- | --- | --- |
| Compare portfolios using the same stock rankings | [Change Top N](https://flowllm-ai.github.io/#axonx) | [Inspect the account in Studio](https://flowllm-ai.github.io/AxonX/en/getting-started/studio) |
| Turn a Python function into a tool an agent can call | [Switch between four clients](https://flowllm-ai.github.io/#flowllm) | [Build your first app](https://flowllm-ai.github.io/flowllm/developers/first-app/) |
| Find what was known before a correction | [Move the news cutoff](https://flowllm-ai.github.io/#finance-mcp) | [Replay a headline offline](https://flowllm-ai.github.io/finance-mcp/docs/en/replay/) |
| Reproduce a backtest from a local archive | [Follow the three steps](https://flowllm-ai.github.io/#walkthrough) | [Check the seven market inputs](https://flowllm-ai.github.io/AxonX/en/research/tushare) |

## 🚀 Quick start

Choose one project and use a fresh Python environment. The badges above show the releases on PyPI. The examples below follow the current source.

| Project | Python | From PyPI | From source |
| --- | --- | --- | --- |
| AxonX | 3.12+ | `pip install axonx` | [Build Studio and install AxonX](https://flowllm-ai.github.io/AxonX/en/getting-started/quickstart) |
| FlowLLM | 3.11+ | `pip install flowllm` | [Install FlowDemo and the News plugin](https://flowllm-ai.github.io/flowllm/start/quickstart/) |
| Finance MCP | 3.11+ | `pip install finance-mcp` | [Set up a local archive](https://flowllm-ai.github.io/finance-mcp/docs/en/quickstart/) |

### AxonX · Hold 5, 10, or 20 stocks?

Use the **source installation** for [the A158 example](https://flowllm-ai.github.io/AxonX/en/research/workflow). The [walkthrough](https://flowllm-ai.github.io/#walkthrough) generates 110 weekdays of synthetic prices for 24 stocks. One model produces the rankings for all three portfolios.

| All-stock pool | Top 5 | Top 10 | Top 20 |
| --- | ---: | ---: | ---: |
| Final net value after 25 sessions | 1.0461 | 1.0271 | 0.9762 |

These are [recorded outputs](https://github.com/FlowLLM-AI/flowllm-ai.github.io/blob/main/src/a158.json) from the synthetic example. All three portfolios start at 0.9995 on April 29, 2024. Move the chart to April 30 and [compare their orders and holdings](https://flowllm-ai.github.io/AxonX/en/research/backtest) when the curves first diverge.

### FlowLLM · Run a job in your terminal

[FlowDemo](https://github.com/FlowLLM-AI/flowllm/tree/main/examples) ships with the source tree. Run the greeting locally without starting a service.

```sh
git clone https://github.com/FlowLLM-AI/flowllm.git
cd flowllm
python -m pip install -e . -e ./examples
flowdemo run greet name=Lin language=en
```

Expect **Hello, Lin!** Change `language=en` to `language=zh` and the same job returns **你好，Lin！**. Follow the [request model](https://github.com/FlowLLM-AI/flowllm/blob/main/examples/flowdemo/plugins/greeting/schema/greet.py) into the [step](https://github.com/FlowLLM-AI/flowllm/blob/main/examples/flowdemo/plugins/greeting/steps/greetings.py), then [call it from an agent](https://flowllm-ai.github.io/flowllm/guide/agents/).

### Finance MCP · Replay a headline as of 10:05

After installation, list the news sources and their collection history without contacting a provider.

```sh
finance-mcp run news_catalog
```

The [offline replay](https://flowllm-ai.github.io/finance-mcp/docs/en/replay/) writes two synthetic records with the same news ID into a temporary archive. The original arrived at **10:03** and a correction arrived at **10:09**.

| Query cutoff | 10:02 | 10:05 | 10:10 |
| --- | --- | --- | --- |
| What `news_read` can return | `insufficient_history` | Original | Correction |

For your own archive, [trace later revisions](https://flowllm-ai.github.io/finance-mcp/docs/en/lifecycle/) or [configure scheduled downloads](https://flowllm-ai.github.io/finance-mcp/docs/en/downloads/).

## 🧩 How the projects fit together

The [Python runtime](https://github.com/agentscope-ai/ReMe/tree/main/app) runs jobs and manages shared components. Each application selects its own plugins. You can see those choices in the defaults for [AxonX](https://github.com/FlowLLM-AI/AxonX/blob/main/axonx/builtin/config/default.yaml), [FlowLLM](https://github.com/FlowLLM-AI/flowllm/blob/main/flowllm/builtin/config/default.yaml), and [Finance MCP](https://github.com/FlowLLM-AI/finance-mcp/blob/main/finance_mcp/builtin/config/default.yaml).

**Finance MCP and AxonX also share a data format.** Archive [Tushare market data](https://flowllm-ai.github.io/finance-mcp/docs/en/tushare/catalog/), then point `AXON_MARKET_ROOT` at the [published snapshot](https://flowllm-ai.github.io/AxonX/en/research/tushare). AxonX can reuse that snapshot and the saved rankings when you change the portfolio size.

## 🛠️ Build and contribute

| Project | Extend it | Contribute |
| --- | --- | --- |
| AxonX | [Write a task plugin](https://flowllm-ai.github.io/AxonX/en/plugins/management) | [Developer setup](https://github.com/FlowLLM-AI/AxonX/blob/main/CONTRIBUTING.md) |
| FlowLLM | [Package a reusable plugin](https://flowllm-ai.github.io/flowllm/developers/plugins/) | [Developer setup](https://github.com/FlowLLM-AI/flowllm/blob/main/CONTRIBUTING.md) |
| Finance MCP | [Query the archive from Python](https://flowllm-ai.github.io/finance-mcp/docs/en/api/) | [Developer setup](https://github.com/FlowLLM-AI/finance-mcp/blob/main/CONTRIBUTING.md) |
