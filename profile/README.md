<h1 align="center">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/flowllm-ai.svg" width="460" alt="FlowLLM-AI">
</h1>

<p align="center">
  <strong>Three open-source Python projects built on <a href="https://github.com/agentscope-ai/ReMe/tree/main/app">reme-app</a></strong>
</p>

<p align="center">
  <a href="https://flowllm-ai.github.io/AxonX/en/getting-started/quickstart">AxonX</a> ·
  <a href="https://flowllm-ai.github.io/flowllm/start/quickstart/">FlowLLM</a> ·
  <a href="https://flowllm-ai.github.io/finance-mcp/docs/en/quickstart/">Finance&nbsp;MCP</a> ·
  <a href="https://github.com/FlowLLM-AI/.github/blob/main/profile/README_ZH.md">简体中文</a>
</p>

<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-mobile.svg">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-projects.svg" width="100%" alt="AxonX compares portfolios, FlowLLM exposes Python jobs, and Finance MCP replays news. All three use reme-app.">
</picture>

## 🚀 Try a project

**[AxonX](https://github.com/FlowLLM-AI/AxonX) · Reproducible backtests**<br>What changes when you hold 20 stocks instead of 5? [Run Alpha158 on synthetic prices](https://flowllm-ai.github.io/AxonX/en/research/workflow) with the same rankings for both portfolios. Inspect each portfolio’s orders and net value in the [read-only Studio](https://flowllm-ai.github.io/AxonX/en/getting-started/studio).

**[FlowLLM](https://github.com/FlowLLM-AI/flowllm) · A lightweight Python framework for agent-ready apps**<br>[Try FlowDemo](https://flowllm-ai.github.io/flowllm/start/flowdemo/) and edit the greeting in one place. Call the same `greet` job from the CLI, over HTTP or MCP, or with the [Python SDK](https://flowllm-ai.github.io/flowllm/reference/interfaces/).

**[Finance MCP](https://github.com/FlowLLM-AI/finance-mcp) · A financial data archive for AI agents**<br>A headline arrived at 10:03 and a correction followed at 10:09. Which version was available at 10:05? [Replay both versions offline](https://flowllm-ai.github.io/finance-mcp/docs/en/replay/) to find out.

## 🧩 How they fit together

All three projects build directly on [`reme-app`](https://github.com/agentscope-ai/ReMe/tree/main/app), the Python runtime in the ReMe repository. It runs jobs and manages shared components. Each application chooses its own plugins and which jobs to expose.

For a backtest with your own data, archive [Tushare market data](https://flowllm-ai.github.io/finance-mcp/docs/en/tushare/catalog/) with Finance MCP, then [point AxonX at the local snapshot](https://flowllm-ai.github.io/AxonX/en/research/tushare). You can rerun the backtest on the same inputs without downloading them again.
