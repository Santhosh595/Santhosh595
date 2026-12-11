<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0d1117,1b2a4a&height=220&section=header&text=Santhosh%20L&fontSize=52&fontColor=7DD3FC&animation=fadeIn&fontAlignY=32&desc=building%20security%20tools%20for%20AI%20workflows&descSize=17&descColor=e6edf3&descAlignY=54" alt="Santhosh L — building security tools for AI workflows" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&pause=1200&color=7DD3FC&center=true&vCenter=true&width=800&lines=building+and+breaking+security+workflows;correlating+AI-agent+attack+chains;auditing+the+supply+chain+behind+your+codetools" alt="Subtle terminal-style animated line about ongoing security tooling work" />
  </a>
</p>

```text
~/lab/profile
I build small security tools for messy AI workflows, developer tooling, and SOC operations.
```

> **Build small. Verify everything. Ship tools that stay useful.**

## Flagship

**[agentic-attack-chain](https://github.com/Santhosh595/agentic-attack-chain)** — a correlation
engine for AI-agent attack chains, implementing the ATR Correlation Rule Format v1.0.

![CI](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml/badge.svg)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)

An agent that has been prompt-injected does not leave a single obvious trace. The injection
sits in one tool call; the exfiltration sits in another, a few turns later, in a different
session. Detecting that means correlating observations across time and across agents — which
is what this does. It takes ATR-format observations, matches them against correlation rules
(session-scoped, agent-scoped, and delegation-scoped), and emits findings with the evidence
chain attached.

The README states plainly what is built and what is not: two shipped rules, a schema-validated
rule loader, an OTel GenAI bridge, and replayable evidence — but not yet a broad attack
taxonomy. 149 tests, green on Python 3.11 and 3.12.

## CI-verified projects

Every repo below has a GitHub Actions workflow that runs its test suite on every push, with
third-party actions pinned by full SHA. The test counts are what CI actually reports, and the
badges next to each project are live.

| Project | What it does | Tests |
|---|---|---|
| **[agentic-attack-chain](https://github.com/Santhosh595/agentic-attack-chain)** ![CI](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml/badge.svg) | Correlation engine for AI-agent attack chains (ATR Correlation Rule Format v1.0) | 149 |
| **[hook-scanner](https://github.com/Santhosh595/hook-scanner)** ![CI](https://github.com/Santhosh595/hook-scanner/actions/workflows/ci.yml/badge.svg) | Stdlib-only static audit CLI for AI-codetool supply-chain risk — Claude Code hooks, VS Code tasks/extensions, npm install scripts, GitHub Actions workflows, agent instruction files | 46 |
| **[SOC-AutoPilot](https://github.com/Santhosh595/SOC-AutoPilot)** ![CI](https://github.com/Santhosh595/SOC-AutoPilot/actions/workflows/ci.yml/badge.svg) | Autonomous alert triage and investigation agent with a self-learning knowledge base, built on Splunk MCP | 32 |
| **[hackerRack-support-triage](https://github.com/Santhosh595/hackerRack-support-triage)** ![CI](https://github.com/Santhosh595/hackerRack-support-triage/actions/workflows/ci.yml/badge.svg) | Safety-gated, deterministic triage for support requests: prompt-injection detection, domain and request-type classification, and escalation-or-respond routing | 31 |
| **[lean-verify](https://github.com/Santhosh595/lean-verify)** ![CI](https://github.com/Santhosh595/lean-verify/actions/workflows/ci.yml/badge.svg) | CLI harness that reports which Lean 4 theorems and definitions actually compile, severity-ranked, with JSON output and CI exit codes | 28 |
| **[SecureNET-Toolkit-](https://github.com/Santhosh595/SecureNET-Toolkit-)** ![CI](https://github.com/Santhosh595/SecureNET-Toolkit-/actions/workflows/ci.yml/badge.svg) | A suite of standalone Python security tools: FileGuard (AES-256 file encryption), NetworkSniffer (real-time intrusion detection), port scanners, TLS and JWT inspection, security-header analysis, and a unified control-panel dashboard | 26 |
| **[openenv-project](https://github.com/Santhosh595/openenv-project)** ![CI](https://github.com/Santhosh595/openenv-project/actions/workflows/ci.yml/badge.svg) | The full multi-agent RL environment for supply-chain disruption: 8-action decision space, 5-type disruption engine, REINFORCE training code, FastAPI server. Ships trained policy checkpoints | 25 |
| **[THREATLENS](https://github.com/Santhosh595/THREATLENS)** ![CI](https://github.com/Santhosh595/THREATLENS/actions/workflows/ci.yml/badge.svg) | Flask web app that analyses URLs for phishing indicators and returns an explainable, risk-based verdict — including punycode/IDN homograph hosts | 18 |
| **[ctxprobe](https://github.com/Santhosh595/ctxprobe)** ![CI](https://github.com/Santhosh595/ctxprobe/actions/workflows/ci.yml/badge.svg) | Context-poisoning and prompt-injection red-team scanner CLI | 16 |
| **[verix](https://github.com/Santhosh595/verix)** ![CI](https://github.com/Santhosh595/verix/actions/workflows/ci.yml/badge.svg) | Evidence-first multi-modal claim adjudication for insurance damage (car/laptop/package) — visual evidence outranks claim text, with prompt-injection detection and explainable structured decisions | 12 |

## Also on the bench

- **[agent-threat-rules](https://github.com/Santhosh595/agent-threat-rules)** — an open
  detection-rule standard for AI agent security threats: prompt injection, tool poisoning,
  context exfiltration, MCP attacks. Executable, testable rules.
- **[atr-conformance](https://github.com/Santhosh595/atr-conformance)** — stdlib-only validator
  and scorer for ATR rule files and labelled observation streams; the conformance companion to
  the flagship correlation engine above.
- **[deblote](https://github.com/Santhosh595/deblote)** — clean Windows, make old PCs fast
  again: one-line install, dry-run by default, restore point first, user files never touched.
- **[extractor](https://github.com/Santhosh595/extractor)** · **[extractor2](https://github.com/Santhosh595/extractor2)** — small terminal-first automation tools: an OpenRouter free-model watcher and a daily tech-news digest bot for Telegram, both stdlib-only with encrypted secrets.
- **[Supply-Chain-Disruption-Management-OpenEnv-v2.0](https://github.com/Santhosh595/Supply-Chain-Disruption-Management-OpenEnv-v2.0)** — the trained policy files for the environment above.
- **[passkey-security-playbook](https://github.com/Santhosh595/passkey-security-playbook)** —
  a field guide to where passkeys still fail (synced key ecosystems, device compromise,
  recovery flows, MFA bypass) and what organisations should do about it.
- **[mcpsec](https://github.com/Santhosh595/mcpsec)** — design and documentation for a static
  scanner for MCP configurations: hardcoded secrets, over-broad tool permissions,
  unauthenticated admin tools, permissive transports. *Not yet implemented — the repo holds
  the specification, not the tool.*
- **[soc-mini-lab](https://github.com/Santhosh595/soc-mini-lab)** — design for an AI-assisted
  SOC mini-lab: an LLM agent ingests logs, flags suspicious events and proposes
  Sigma/YARA-style detections, with every action behind a human approval gate and an
  append-only audit log. *Not yet implemented — the repo holds the specification, not the
  tool.*

## Current focus

- Making AI-agent behavior easier to **observe, correlate, and audit**.
- Building security automation that is **deterministic, explainable, and human-controlled**.
- Turning research ideas into **small, runnable tools** instead of slideware.

## Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Santhosh595&theme=tokyonight&hide_border=true" alt="GitHub contribution streak for Santhosh595" />
</p>

## Tools I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,pytorch,linux,git,githubactions,sqlite,vscode&theme=dark&perline=8" alt="Tools: Python, Flask, PyTorch, Linux, Git, GitHub Actions, SQLite, VS Code" />
</p>

```text
Security       Prompt injection · AI-agent threats · Phishing · SOC automation
Engineering    Python · Flask · GitHub Actions · Linux · CLI tooling
AI systems     LLM agents · MCP · Reinforcement learning · Evidence pipelines
Principles     Human approval gates · Explainability · Reproducibility · Safe defaults
```

`Python` · `Flask` · `PyTorch / reinforcement learning` · `Splunk MCP` · `Linux` · `Git` · `GitHub Actions` · `security automation` · `phishing analysis` · `prompt-injection testing` · `supply-chain auditing`

## Contact

- GitHub: [@Santhosh595](https://github.com/Santhosh595)
- Email: [lmjsanthosh.l@gmail.com](mailto:lmjsanthosh.l@gmail.com)
- Browse all projects: **[github.com/Santhosh595?tab=repositories](https://github.com/Santhosh595?tab=repositories)**

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=1b2a4a,0d1117&height=120&section=footer" alt="" />
</p>
