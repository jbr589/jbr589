# Joffray Braga

Software engineer and Java/JEE tech lead. I build LLM agent systems: orchestration, evaluation, guardrails, token cost and local inference.

Clermont-Ferrand, France. Remote.

## What I build

The five public repositories are one line of work seen from different sides: how to run agents you can trust, and how to measure what a model really does.

- **Compiler and orchestrator.** [`magcc`](https://github.com/jbr589/magcc) lets you define an agentic setup once (agents, model tiers, commands, hooks, guardrails) and compiles it to Claude Code, opencode and pi, stating what each target cannot express. [`jbr-orchestrator`](https://github.com/jbr589/jbr-orchestrator) is a real multi-agent orchestration setup built with it, published to be forked rather than used as is.
- **Local inference.** [`jbr-inference`](https://github.com/jbr589/jbr-inference) puts one OpenAI-compatible API in front of GPU (llama.cpp) and NPU (OpenVINO) backends, so a client does not care where a model runs.
- **A model, measured.** [`pokerlm`](https://github.com/jbr589/pokerlm) is a small poker language model, a transformer written from scratch, with its data pipeline, probes and an evaluation bench. Poker is the pretext: a formal language where what the model learned can be checked mechanically, including where it falls short: it learned the structure of the game and beats an always-fold agent head to head (+70.6 BB/100), yet on a bench of 52 handwritten situations it picks the expected action less often than that same agent would (14/52 vs 16/52). It has also been played against Claude models and against rule-based bots (it loses to the aggressive ones: −95.90 BB/100 against tight-aggressive), with confidence intervals and the raw logs published.
- **Agent and human on one canvas.** [`pairsketch`](https://github.com/jbr589/pairsketch) is a shared Excalidraw canvas between a human in the browser and an agent that edits a plain file: the file is the canvas, no plugin and no protocol to learn.

In progress: an evaluated RAG project, built eval-first.

## Projects

| Project | What it is | Status | Get it |
|---|---|---|---|
| [`magcc`](https://github.com/jbr589/magcc) | Define an agentic setup once, compile it to Claude Code, opencode and pi | v0.2.0 | [![npm](https://img.shields.io/npm/v/@jbr589/magcc)](https://www.npmjs.com/package/@jbr589/magcc) |
| [`jbr-orchestrator`](https://github.com/jbr589/jbr-orchestrator) | Multi-agent orchestration setup, compiled by magcc; meant to be forked | v0.1.2 | [![release](https://img.shields.io/github/v/release/jbr589/jbr-orchestrator)](https://github.com/jbr589/jbr-orchestrator/releases/latest) |
| [`jbr-inference`](https://github.com/jbr589/jbr-inference) | Local inference service, OpenAI-compatible API over GPU and NPU backends | v0.1.3 | [![PyPI](https://img.shields.io/pypi/v/jbr-inference)](https://pypi.org/project/jbr-inference/) |
| [`pokerlm`](https://github.com/jbr589/pokerlm) | Small poker language model from scratch, with data pipeline, probes and evaluation bench | v0.1.3 | [![PyPI](https://img.shields.io/pypi/v/pokerlm)](https://pypi.org/project/pokerlm/) |
| [`pairsketch`](https://github.com/jbr589/pairsketch) | Shared Excalidraw canvas between a human in the browser and an agent editing a plain file | v0.1.0 | [![npm](https://img.shields.io/npm/v/@jbr589/pairsketch)](https://www.npmjs.com/package/@jbr589/pairsketch) |

## How I work

- **Eval-first.** A claim about a model or an agent is backed by a command that was actually run, and the numbers that look bad are published next to the ones that look good.
- **Guardrails over prompts.** Rules that matter are enforced by hooks and checks, not left to a system prompt.
- **Explicit lossy compilation.** A target that cannot express a feature says so at build time; nothing is dropped silently.
- **Zero-drift CI.** Generated files must be byte-for-byte reproducible from their source; any drift fails the build.
- **Token cost is a design constraint**, measured per agent and per phase, not discovered on the invoice.

## Contact

[LinkedIn](https://www.linkedin.com/in/joffray-braga-a9ba0bb3) · [joffraybraga@gmail.com](mailto:joffraybraga@gmail.com)
