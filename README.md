<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=620&lines=Building+Observable+AI+Agents+%26+Apps;Agent+Runtime+%C2%B7+Structured+LLM+%C2%B7+Eval;TypeScript+%C2%B7+Python+%C2%B7+Open+Source" alt="Typing SVG" />

**Zeyu** · 专注 LLM Agent 运行时、强约束结构化生成与可评测 AI 应用工程，同时活跃于开源社区贡献。

</div>

## 🔭 Focus

- **Agent 运行时与工具调用**：实现多轮工具调用循环、Pydantic 参数校验、并行执行、错误自恢复、上下文压缩与 Token 预算控制，并落盘 SQLite Trace 与可视化面板
- **强约束结构化生成**：以两阶段规划与 SSE 流式 NDJSON 校验（Zod + 规则引擎 + 有界修复环）保障 LLM 输出稳定性，支持离线 `replay` 复现与评测闭环
- **数据与模型工程**：实践 DuckDB 只读数据源接入、RAG 分块与重排成本审计，以及小参数模型 QLoRA（4-bit NF4）微调配方
- **开源生态协作**：向 `antvis/AVA`、`inclusionAI/Avernet`、`inclusionAI/ling-cookbook` 等项目持续提交数据源、Agent 接入与工程修复 PR

## 🧩 Featured Projects

| 项目 | 说明 | 技术 |
| --- | --- | --- |
| [intentform](https://github.com/Zeyu66666/intentform) | 意卷 · 自然语言表单/考卷生成引擎：两阶段规划、SSE 流式 NDJSON 逐行校验与有界修复环，内置学科 SVG 绘图与离线 `replay` 评测闭环 | TypeScript · React · Node.js · SQLite · Zod |
| [miniagent-runtime](https://github.com/Zeyu66666/miniagent-runtime) | 轻量、可观测、可评测的 Agent 运行时：Pydantic 参数校验、并行工具执行、上下文压缩、Token 预算熔断、SQLite Trace 与 React 面板 | Python · FastAPI · Pydantic · React · SQLite |

## 🌱 Open Source

已合并的开源贡献（merged）：

- **[antvis/AVA#1223](https://github.com/antvis/AVA/pull/1223)** · **[#1224](https://github.com/antvis/AVA/pull/1224)** — 新增 Atlassian Statuspage DuckDB 只读数据源，以及 RAG 分块与重排成本审计案例
- **[inclusionAI/Avernet#5443](https://github.com/inclusionAI/Avernet/pull/5443)** · **[#5446](https://github.com/inclusionAI/Avernet/pull/5446)** — 基于 BCN V3 接入 CrewAI Agent 玩家，并为游戏面板新增高对比度无障碍主题
- **[inclusionAI/ling-cookbook#37](https://github.com/inclusionAI/ling-cookbook/pull/37)** — 补充 Ling-3.0-tiny Python Traceback2Fix QLoRA（4-bit NF4）微调配方
- **[Wahwayhale/dsh-connect-doubao#60](https://github.com/Wahwayhale/dsh-connect-doubao/pull/60)** · **[#61](https://github.com/Wahwayhale/dsh-connect-doubao/pull/61)** · **[#62](https://github.com/Wahwayhale/dsh-connect-doubao/pull/62)** — 修复工具调用围栏解析、风控状态识别，并接入浅色/深色主题 token

正在评审中（in review）：

- **[inclusionAI/Avernet#5818](https://github.com/inclusionAI/Avernet/pull/5818)** — 修正非终局取消后的状态推进与 PK 投票恢复作用域
- **[antvis/G2Plot#3972](https://github.com/antvis/G2Plot/pull/3972)** — 新增对象存储与 CDN 回源流量成本优化诊断场景

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nodejs,fastapi,vite,tailwind,sqlite,docker,pnpm,git&perline=12" alt="Tech stack" />
</p>

**AI / Agent**：Tool Calling · Pydantic · Zod · CrewAI · QLoRA · RAG Eval　**Data**：DuckDB · SQLite · NDJSON / SSE

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Zeyu66666/Zeyu66666/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Zeyu66666/Zeyu66666/output/github-snake.svg" alt="Contribution snake" />
</picture>
