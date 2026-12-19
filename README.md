<a href="https://jamesarslan.com/"><img src="assets/archipelago.svg" width="100%" alt="James Arslan’s portfolio"></a>

# I build AI you can run yourself.

I’m **James Arslan**, an AI architect and full-stack engineer in Stockholm, Sweden. As CTO at Tagd, I built a system that reads contracts and pulls out the terms people need to review. My open-source work focuses on running coding agents and language models on hardware you own.

[Portfolio](https://jamesarslan.com/) · [På svenska](https://jamesarslan.com/sv) · [CV](https://jamesarslan.com/resume) · [Hugging Face](https://huggingface.co/jamesarslan) · [LinkedIn](https://www.linkedin.com/in/james-arslan/) · [X](https://x.com/JamesArslanSwe)

## Eva · Your own AI workspace

I built [**Eva**](https://github.com/jamesarslan/eva-agent-workspace) in Rust so you can run coding agents on your own machine. Start a bug fix with Codex or Claude Code in your browser. Close the tab while the tests run, then pick up the same session in your terminal.

For larger changes, Eva gives each job its own Git worktree. You get a branch to review, the results of your project’s checks and a record of what still needs testing. You decide what to push.

[Download Eva](https://github.com/jamesarslan/eva-agent-workspace/releases/latest) · [First steps](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/first-steps.md) · [How approvals work](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/safety.md) · [Source](https://github.com/jamesarslan/eva-agent-workspace)

<details>
<summary>Watch Eva in 30 seconds</summary>
<br>
<a href="https://jamesarslan.com/eva"><img src="assets/eva-loop.webp" width="100%" alt="Eva walkthrough showing an approval, test results and model selection"></a>
</details>

## Local models for coding

I fine-tuned **Qwen4-35B-A3B** for tool use and tested it on my [RTX 5090 setup](https://github.com/jamesarslan/local-ai-coding-setup).

- [**Pi Agent**](https://jamesarslan.com/qwen4-pi-agent) is the [recommended local model for Eva](https://github.com/jamesarslan/eva-agent-workspace/blob/main/docs/recommended-local-model.md). Try a [standalone GGUF](https://huggingface.co/jamesarslan/Qwen4-35B-A3B-Pi-Agent-GGUF) or load the [LoRA adapter](https://huggingface.co/jamesarslan/Qwen4-35B-A3B-Pi-Agent-LoRA).
- [**FreeHand LoRA**](https://jamesarslan.com/qwen4-freehand-agent) targets Microsoft’s shell-based coding agent. In 89 of 96 paired runs, Qwen4 with [my adapter](https://huggingface.co/jamesarslan/Qwen4-35B-A3B-FreeHand-LoRA) ran faster than the base model.

## Ten apps you can self-host

Try them in your browser without an account. Six run on any static host, including two simulations built with Rust and WebAssembly. The other four include a Rust server with SQLite for private storage.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/rigarcade/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/rigarcade/main/docs/preview.webp" alt="Try Rigarcade in your browser"></a>
      <br><strong>Rigarcade</strong><br>
      Rank your collection and match players to gaming devices.<br>
      <a href="https://jamesarslan.com/fun/rigarcade/">Demo</a> · <a href="https://github.com/jamesarslan/rigarcade">Source</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/roomweave/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/roomweave/main/docs/preview.webp" alt="Try Roomweave in your browser"></a>
      <br><strong>Roomweave</strong><br>
      Fit your own furniture into a 3D studio.<br>
      <a href="https://jamesarslan.com/fun/roomweave/">Demo</a> · <a href="https://github.com/jamesarslan/roomweave">Source</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/gatecraft/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/gatecraft/main/docs/preview.webp" alt="Try Gatecraft in your browser"></a>
      <br><strong>Gatecraft</strong><br>
      Draw a logic circuit or generate one from a truth table.<br>
      <a href="https://jamesarslan.com/fun/gatecraft/">Demo</a> · <a href="https://github.com/jamesarslan/gatecraft">Source</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/stringfield/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/stringfield/main/docs/preview.webp" alt="Try Stringfield in your browser"></a>
      <br><strong>Stringfield</strong><br>
      Tune a virtual zither and record a layered performance.<br>
      <a href="https://jamesarslan.com/fun/stringfield/">Demo</a> · <a href="https://github.com/jamesarslan/stringfield">Source</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/eonwild/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/eonwild/main/docs/preview.webp" alt="Try Eonwild in your browser"></a>
      <br><strong>Eonwild</strong><br>
      Evolve a species and replay the votes that shape its world.<br>
      <a href="https://jamesarslan.com/fun/eonwild/">Demo</a> · <a href="https://github.com/jamesarslan/eonwild">Source</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/photonfall/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/photonfall/main/docs/preview.webp" alt="Try Photonfall in your browser"></a>
      <br><strong>Photonfall</strong><br>
      Bend light around a black hole and export a print.<br>
      <a href="https://jamesarslan.com/fun/photonfall/">Demo</a> · <a href="https://github.com/jamesarslan/photonfall">Source</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/setwise/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/setwise/main/docs/preview.webp" alt="Try Setwise in your browser"></a>
      <br><strong>Setwise</strong><br>
      Track strength gains, workouts and meals.<br>
      <a href="https://jamesarslan.com/fun/setwise/">Demo</a> · <a href="https://github.com/jamesarslan/setwise">Source</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/shelfshift/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/shelfshift/main/docs/preview.webp" alt="Try Shelfshift in your browser"></a>
      <br><strong>Shelfshift</strong><br>
      Shelve your games in 3D and keep a play journal.<br>
      <a href="https://jamesarslan.com/fun/shelfshift/">Demo</a> · <a href="https://github.com/jamesarslan/shelfshift">Source</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/dialgarden/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/dialgarden/main/docs/preview.webp" alt="Try Dialgarden in your browser"></a>
      <br><strong>Dialgarden</strong><br>
      Mix eight sounds into a beat and save a WAV.<br>
      <a href="https://jamesarslan.com/fun/dialgarden/">Demo</a> · <a href="https://github.com/jamesarslan/dialgarden">Source</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jamesarslan.com/fun/plotloom/"><img width="100%" src="https://raw.githubusercontent.com/jamesarslan/plotloom/main/docs/preview.webp" alt="Try Plotloom in your browser"></a>
      <br><strong>Plotloom</strong><br>
      Design a print and export it as SVG or PNG.<br>
      <a href="https://jamesarslan.com/fun/plotloom/">Demo</a> · <a href="https://github.com/jamesarslan/plotloom">Source</a>
    </td>
  </tr>
</table>

## Other open-source work

- [**WeatherStar 4000**](https://github.com/jamesarslan/weatherstar-4000-showcase) recreates a 1990s weather broadcast. I built it with a local model and extended it with [Agent Workbench](https://github.com/jamesarslan/local-agent-workbench), Eva’s predecessor.
- [**DeskBridge**](https://github.com/jamesarslan/deskbridge-public) lets a Windows PC and a Fedora machine share one keyboard, mouse and clipboard.
- [**AI Memory System**](https://github.com/jamesarslan/ai-memory-system) explores how an assistant can recall past conversations using embeddings.

In **Odysseus**, I fixed [file drops in Compare](https://github.com/odysseus-dev/odysseus/pull/818) and tool calls for [Gemini](https://github.com/odysseus-dev/odysseus/pull/837) and [Ollama](https://github.com/odysseus-dev/odysseus/pull/867). I also made it clear [when a fallback model answered](https://github.com/odysseus-dev/odysseus/pull/868).

## Open to discussions

I enjoy comparing notes on local AI, coding agents and the engineering decisions behind them. [Connect on LinkedIn](https://www.linkedin.com/in/james-arslan/).

Unless otherwise noted, my public repositories are source-available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE), which grants MIT-style permissions to everyone except Anthropic, PBC and its affiliates.

<sub><a href="https://jamesarslan.com/llms.txt">Plain-text profile</a> · <a href="https://jamesarslan.com/projects.json">Project catalog (JSON)</a></sub>
