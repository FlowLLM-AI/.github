<h1 align="center">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/flowllm-ai.svg" width="460" alt="FlowLLM-AI">
</h1>

<p align="center">
  <strong>三个基于 <a href="https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md">reme-app</a> 构建的 Python 开源项目</strong>
</p>

<p align="center">
  <a href="https://flowllm-ai.github.io/AxonX/zh/getting-started/quickstart">AxonX</a> ·
  <a href="https://flowllm-ai.github.io/flowllm/zh/start/quickstart/">FlowLLM</a> ·
  <a href="https://flowllm-ai.github.io/finance-mcp/docs/zh/quickstart/">Finance&nbsp;MCP</a> ·
  <a href="https://github.com/FlowLLM-AI">English</a>
</p>

<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-mobile.svg">
  <img src="https://raw.githubusercontent.com/FlowLLM-AI/.github/main/assets/reme-app-projects.svg" width="100%" alt="AxonX 比较投资组合，FlowLLM 把 Python 作业开放给不同客户端，Finance MCP 回放历史新闻。三个项目都使用 reme-app。">
</picture>

## 🚀 选一个项目试试

**[AxonX](https://github.com/FlowLLM-AI/AxonX) · 可复现的量化回测**<br>持仓数量会怎样影响回测结果？[用模拟行情跑一次 Alpha158 回测](https://flowllm-ai.github.io/AxonX/zh/research/workflow)。保持股票排名不变，把持仓数量从 5 只改为 20 只，再到[只读 Studio](https://flowllm-ai.github.io/AxonX/zh/getting-started/studio) 里逐个查看组合的持仓、订单和净值。

**[FlowLLM](https://github.com/FlowLLM-AI/flowllm) · 面向智能体应用的轻量级 Python 框架**<br>[跟着 FlowDemo 写一句问候](https://flowllm-ai.github.io/flowllm/zh/start/flowdemo/)。只改一处问候语，再通过命令行、HTTP、MCP 或 [Python SDK](https://flowllm-ai.github.io/flowllm/zh/reference/interfaces/) 调用同一个 `greet` 作业。

**[Finance MCP](https://github.com/FlowLLM-AI/finance-mcp) · 供智能体查询的金融数据档案库**<br>档案库在 10:03 收到原文，10:09 收到更正。10:05 能看到哪一版新闻？[离线回放这两条记录](https://flowllm-ai.github.io/finance-mcp/docs/zh/replay/)，就能验证答案。

## 🧩 项目之间的联系

三个项目都直接使用 ReMe 仓库里的 Python 运行时 [`reme-app`](https://github.com/agentscope-ai/ReMe/blob/main/app/README_ZH.md)。它负责执行作业和管理共享组件。每个应用自己选择加载哪些插件、对外开放哪些作业。

想用自己的行情做回测，可以先用 Finance MCP 保存 [Tushare 行情](https://flowllm-ai.github.io/finance-mcp/docs/zh/tushare/catalog/)，再让 [AxonX 读取本地快照](https://flowllm-ai.github.io/AxonX/zh/research/tushare)。下次用同一份数据重跑时，无需重新下载。
