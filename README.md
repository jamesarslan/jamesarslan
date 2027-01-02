<a href="https://jamesarslan.com/"><img src="assets/archipelago.svg" width="100%" alt="James Arslan’s portfolio"></a>

# James Arslan

I’m a software engineer in Stockholm and CTO at **Tagd**. I lead development of our contract software and helped build a service that flags terms for human review.

Previously, as CTO at **Alexum**, I led the team behind Alexum One, an ERP system for finance, logistics, workforce planning and analytics. Before moving to Sweden, I worked in studios and as a freelancer in web development, web design and graphic design.

[Portfolio in English](https://jamesarslan.com/) · [CV in English](https://jamesarslan.com/resume) · [Portfölj på svenska](https://jamesarslan.com/sv) · [CV på svenska](https://jamesarslan.com/sv/resume)

## Eva · A coding agent you can check

I built [Eva](https://github.com/jamesarslan/eva-agent-workspace) in Rust for macOS, Windows and Linux. I wanted my test, not the model, to tell me when a bug was fixed.

[Download the latest public beta](https://github.com/jamesarslan/eva-agent-workspace/releases/latest) · [First steps](https://jamesarslan.github.io/eva-agent-workspace/docs/first-steps/) · [Standalone terminal CLI](https://github.com/jamesarslan/eva-agent-cli)

**One session, one decision.** I can ask Eva to read a project without changing it, then start a separate session for the fix. Granting full access to that session doesn’t change the project defaults. [See how Work handles access](https://jamesarslan.github.io/eva-agent-workspace/#new).

**The one-cent bug.** I asked a local model to fix a discount in a sample shop. All three project tests passed. But 5% off 1,010 cents leaves 959½, and this shop rounds half cents down. My separate `eva run --check` test expected **959 cents** and got **960**. Eva gave the failure back to the model. The next fix passed.

[Watch the fix · 36 s](https://jamesarslan.com/eva#film) · [Choose a model on another computer · 32 s](https://jamesarslan.com/eva#choose-a-machine)

<p align="center"><a href="https://jamesarslan.com/eva#terminal"><img src="assets/eva-check.png" width="550" alt="Shortened terminal excerpt. The first independent check fails. Eva edits price.js, then the same check passes."></a></p>

## Testing local models

- [Qwen4 tool calls](https://jamesarslan.com/qwen4-pi-agent). I trained a 25.87 MiB adapter. On 1,820 BFCL v3 cases, I counted 203 errors with it and 443 without.
- [Inkling on one RTX 5090](https://jamesarslan.com/inkling-rtx-5090). The first run passed 37 of 51 SWE-bench Pro V2 HARD tasks. Three more passed with the same patches after I restored missing test dependencies.

The DUNNO Engine team used [pi20-bench](https://github.com/jamesarslan/pi20-bench), my set of 20 coding tasks, in a [300-run audit](https://github.com/lotar/dunno-engine/blob/main/CREDITS.md).

## Two games, one HTML file each

[Fly over an island in Bytewing](https://jamesarslan.com/fun/bytewing/) or [face the Asylum Warden in Vesperfall](https://jamesarslan.com/fun/vesperfall/). Each runs offline and fits in under 100 KB.

[Bytewing source](https://github.com/jamesarslan/bytewing) · [Vesperfall source](https://github.com/jamesarslan/vesperfall) · [More browser projects](https://jamesarslan.com/#fun-projects)
