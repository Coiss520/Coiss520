<!--
GitHub profile README for https://github.com/Coiss520.
发布方式：新建 public 仓库 Coiss520/Coiss520，把本文件内容提交为 README.md。
如果愿意公开真实姓名，可把第一行改成 "Hi, I'm <你的名字>"；不写也不影响。
-->

# Hi, I'm Coiss520

Second-year master's student in **Computer Technology (计算机技术)** at
**Chongqing University of Posts and Telecommunications (CQUPT)**.  
Targeting **2027 summer internship and fall recruitment** roles in LLM
inference, LLM algorithms, and agents.

## What I'm building

### AgenticKV-Sim — ModelScope AI Open 2027, Track 3.2 (v0)

A CPU-first trace, replay, and KV-cache simulator for multi-turn agentic LLM
workloads.

- Works with AgentX/Weka traces: main/subagent sessions, arrival timing,
  tool waits, and 64-token block hashes;
- Handles trace-local hash IDs with explicit per-trace namespacing;
- Implements a leaf-only radix-style prefix cache with
  `lru` / `slru` / `priority` / `tlru` eviction scoring;
- Current status: v0 reference implementation, 13 tests passing, offline-only;
  **not yet aligned with a real SGLang server**;
- Public code and experiment log: public release in preparation.

### Kaggle Generalist Gaming Agent — ongoing

- Multi-turn game agent development with Python / PyTorch and coding agents;
- Focus on tool use, state management, and reproducible evaluation;
- Code and results: in progress.

## Skills

- Python, PyTorch
- LLM inference basics: KV cache, prefix caching, trace replay
- Agent systems: tool use, multi-turn session state, evaluation harnesses
- Coding-agent workflows: implementation, tests, experiment logs
- Currently studying SGLang radix-cache internals and eviction policies

## Education

- **Chongqing University of Posts and Telecommunications**
  - M.Eng. in Computer Technology (计算机技术), currently in the second year
  - Engineering focus: LLM inference and agents

## Contact

- GitHub: [https://github.com/Coiss520](https://github.com/Coiss520)

Open to internship opportunities and technical collaboration in LLM inference
and agent systems.
