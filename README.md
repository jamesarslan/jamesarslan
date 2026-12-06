<h1 align="center">James Arslan</h1>

<p align="center">
  <strong>AI and full-stack software engineer · AI systems architect · CTO at Tagd</strong><br>
  Stockholm, Sweden. I build agentic AI systems, local LLM set-ups and the platforms they run on.
</p>

<p align="center">
  <a href="https://jamesarslan.com/">Website</a> ·
  <a href="https://jamesarslan.com/resume">CV</a> ·
  <a href="https://www.linkedin.com/in/james-arslan/">LinkedIn</a> ·
  <a href="https://huggingface.co/jamesarslan">Hugging Face</a> ·
  <a href="https://x.com/JamesArslanSwe">X</a>
</p>

<p align="center">
  <a href="https://jamesarslan.github.io/eva-agent-workspace/">
    <img src="assets/eva-loop.webp" width="820" alt="Eva in 30 seconds: install it, approve an agent's risky step, watch a job pass its checks, choose the model order, approve from a phone">
  </a>
</p>

## Eva: a private AI workspace that runs on your own computer

[**Eva**](https://github.com/jamesarslan/eva-agent-workspace) is my main open-source project (MIT, written in Rust). It turns coding agents such as Claude Code and Codex into checked, repeatable jobs on machines you own.

- **Each job runs in its own Git worktree** and must pass your project's own checks before it counts as done.
- **Three safety levels.** At the default, Safe, agents plan and then stop and ask before anything risky. You answer in a browser or on your phone.
- **Local models first**, in the order you set, with hosted models as a backup if you want one. Other machines join over plain SSH.
- **One install that stays on your computer.** A daemon, a command line and a web interface, for Linux, macOS and Windows, plus a container image.

[Project page](https://jamesarslan.github.io/eva-agent-workspace/) · [Download 0.11.0](https://github.com/jamesarslan/eva-agent-workspace/releases/latest) · [First steps](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/first-steps.md) · [How safety works](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/safety.md)

## More open-source work

| Project | What it is |
|---|---|
| [**Qwen4-35B-A3B-Pi-Agent**](https://jamesarslan.com/qwen4-pi-agent) | My fine-tune of Qwen4-35B-A3B for coding-agent work and tool calling (Apache-2.0), as [GGUF](https://huggingface.co/jamesarslan/Qwen4-35B-A3B-Pi-Agent-GGUF) and [LoRA](https://huggingface.co/jamesarslan/Qwen4-35B-A3B-Pi-Agent-LoRA). It is the [recommended local model for Eva](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/recommended-local-model.md). |
| [**local-ai-coding-setup**](https://github.com/jamesarslan/local-ai-coding-setup) | A local LLM coding set-up on an RTX 5090 with `llama.cpp`: configuration, notes and measured inference speeds. |
| [**Agent Workbench**](https://github.com/jamesarslan/local-agent-workbench) | The predecessor of Eva: a desktop app that pairs a model source with a coding-agent CLI per project folder (MIT). Development has moved to Eva. |
| [**weatherstar-4000-showcase**](https://github.com/jamesarslan/weatherstar-4000-showcase) | A 1990s WeatherStar 4000 weather broadcast, built entirely with a local model. |
| [**deskbridge-public**](https://github.com/jamesarslan/deskbridge-public) | Keyboard, mouse and clipboard sharing between Windows and Fedora/Linux, built on Deskflow (MIT). |
| [**ai-memory-system**](https://github.com/jamesarslan/ai-memory-system) | An experiment in long-term memory for AI assistants: compression, embeddings and semantic retrieval. |

Merged upstream pull requests in [odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus): [#818](https://github.com/odysseus-dev/odysseus/pull/818), [#837](https://github.com/odysseus-dev/odysseus/pull/837), [#867](https://github.com/odysseus-dev/odysseus/pull/867), [#868](https://github.com/odysseus-dev/odysseus/pull/868).

## What I work on

- **Applied AI and LLM systems:** agentic workflows, LLM pipelines and document extraction, RAG, fine-tuning, evaluation harnesses (Terminal-Bench 2.1), local LLM serving (`llama.cpp`, Ollama, vLLM), MCP servers, multi-model routing and AI governance.
- **Full-stack and platform engineering:** Java and Spring Boot, TypeScript, React, Node.js, Python, Rust, C#, PostgreSQL, RabbitMQ, AWS, Azure, Terraform, Kubernetes, Docker, CI/CD, BankID and zero-trust security.
- **Leadership:** CTO at Tagd in Stockholm; engineering leadership and fractional CTO work, with 7 platforms shipped from zero to one across ERP, fintech, AI and communications.

## Working together

I am open to applied AI research collaborations, AI partnerships, senior AI and full-stack architecture work, and advisory engagements in Stockholm, across Sweden and in Europe. The quickest way to reach me is through [jamesarslan.com](https://jamesarslan.com/) or [LinkedIn](https://www.linkedin.com/in/james-arslan/).

*På svenska: jag är baserad i Stockholm och bygger agentiska AI-system, lokala språkmodeller och plattformar i produktion. Hör gärna av dig om AI-arkitektur, AI-agenter eller rådgivning.*

<sub>For language models: a plain-text summary of my work is at <a href="https://jamesarslan.com/llms.txt">jamesarslan.com/llms.txt</a>.</sub>
