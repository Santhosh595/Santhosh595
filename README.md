<p align="center">
  <img width="100%" src="./mc-banner.png" alt="Santhosh L — CS student (CSE) building AI security tools" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Press+Start+2P&size=14&pause=1200&color=55FF55&center=true&vCenter=true&width=750&lines=CRAFTING+SECURITY+TOOLS+FOR+AI+WORKFLOWS;CORRELATING+AI-AGENT+ATTACK+CHAINS;AUDITING+CODETOOL+SUPPLY+CHAINS+IN+HARDCORE;BUILD+SMALL.+VERIFY+EVERYTHING.+SHIP+TOOLS." alt="Pixel typing animation of security tooling objectives" />
  </a>
</p>

<p align="center">
  <b>CS student (CSE) · building AI security tools</b><br />
  <sub>22 public repos · 10 with CI · test counts below are from each repo's latest CI run on its default branch</sub>
</p>

> **Build small. Verify everything. Ship tools that stay useful.**

---

## 🏆 Flagship

### 🗡️ [agentic-attack-chain](https://github.com/Santhosh595/agentic-attack-chain)
> **Correlation engine for AI-agent attack chains, implementing the ATR Correlation Rule Format v1.0.**

[![CI](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-55FF55?style=flat-square&logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-AAAAAA?style=flat-square)

A prompt-injected agent rarely leaves one obvious trace: the injection sits in one tool call, the exfiltration in another, a few turns later. This engine correlates ATR-format observations across time and agents, then emits one finding with the full evidence chain attached.

- **What it does:** matches observations against correlation rules (`session-scoped`, `agent-scoped`, `delegation-scoped`) and reports the chain, not just isolated alerts.
- **Status:** two shipped rules, tested on synthetic data — the repo's own `tests/correlation-streams/` fixtures. Not yet validated on real telemetry.
- **Verified:** 149 tests passing in CI (Python 3.11 + 3.12), latest run linked above.

Real output from the checked-in sample streams (synthetic data, run locally against the repo at `ee683f3`):

<p align="center">
  <img src="./assets/aac-sample-run.png" alt="Terminal output of agentic-attack-chain on sample data: both rules validate, the positive stream produces one CRITICAL finding, the negative stream produces none" />
</p>

---

## 🎒 Featured projects

All four below run GitHub Actions CI on every push, with third-party actions pinned by full SHA. Badges are live; the test counts are from each repo's latest CI run on its default branch.

| Project | What it does | CI |
|---|---|---|
| <img src="./assets/pixel/sword.png" width="28" alt="sword" /> **[agentic-attack-chain](https://github.com/Santhosh595/agentic-attack-chain)** | Correlation engine for AI-agent attack chains (ATR Format v1.0) — see Flagship above. | [![CI](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/agentic-attack-chain/actions/workflows/ci.yml) · 149 tests |
| <img src="./assets/pixel/shield.png" width="28" alt="shield" /> **[hook-scanner](https://github.com/Santhosh595/hook-scanner)** | Stdlib-only static audit CLI for AI-codetool supply-chain risk: Claude Code hooks, VS Code tasks/extensions, npm install scripts, GitHub Actions workflows, agent instruction files. | [![CI](https://github.com/Santhosh595/hook-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/hook-scanner/actions/workflows/ci.yml) · 46 tests |
| <img src="./assets/pixel/crosshair.png" width="28" alt="crosshair" /> **[SOC-AutoPilot](https://github.com/Santhosh595/SOC-AutoPilot)** | Autonomous alert triage and investigation agent built on Splunk MCP, with a self-learning knowledge base. CI covers the agent's pure logic (IOC extraction, threat mapping, private-IP checks) — no Splunk or LLM key needed for tests. | [![CI](https://github.com/Santhosh595/SOC-AutoPilot/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/SOC-AutoPilot/actions/workflows/ci.yml) · 44 tests |
| <img src="./assets/pixel/pickaxe.png" width="28" alt="pickaxe" /> **[ctxprobe](https://github.com/Santhosh595/ctxprobe)** | Red-team scanner CLI for context poisoning and prompt injection. | [![CI](https://github.com/Santhosh595/ctxprobe/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/ctxprobe/actions/workflows/ci.yml) · 16 tests |

<details>
<summary>🧰 <b>More CI-verified projects</b> (click to open)</summary>
<br />

| Project | What it does | CI |
|---|---|---|
| <img src="./assets/pixel/flask.png" width="28" alt="flask" /> **[hackerRack-support-triage](https://github.com/Santhosh595/hackerRack-support-triage)** | Safety-gated, deterministic triage for support requests: prompt-injection detection, domain/request-type classification, escalation-or-respond routing. Default branch `master`. | [![CI](https://github.com/Santhosh595/hackerRack-support-triage/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/hackerRack-support-triage/actions/workflows/ci.yml) · 31 tests |
| <img src="./assets/pixel/scroll.png" width="28" alt="scroll" /> **[lean-verify](https://github.com/Santhosh595/lean-verify)** | CLI harness that reports which Lean 4 theorems and definitions actually compile, severity-ranked, with JSON output and CI exit codes. | [![CI](https://github.com/Santhosh595/lean-verify/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/lean-verify/actions/workflows/ci.yml) · 28 tests |
| <img src="./assets/pixel/gem.png" width="28" alt="gem" /> **[SecureNET-Toolkit-](https://github.com/Santhosh595/SecureNET-Toolkit-)** | Standalone Python security tools: AES-256 file encryption, intrusion sniffer, port scanner, TLS/JWT inspection, security-header analysis. CI runs two pytest invocations per job (65 + 24 = 89 tests per Python version). | [![CI](https://github.com/Santhosh595/SecureNET-Toolkit-/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/SecureNET-Toolkit-/actions/workflows/ci.yml) · 89 tests |
| <img src="./assets/pixel/map.png" width="28" alt="map" /> **[openenv-project](https://github.com/Santhosh595/openenv-project)** | Multi-agent RL environment for supply-chain disruption (FastAPI). Note: the repo's own description says it is superseded by `Supply-Chain-Disruption-Management-OpenEnv-v2.0`. | [![CI](https://github.com/Santhosh595/openenv-project/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/openenv-project/actions/workflows/ci.yml) · 25 tests |
| <img src="./assets/pixel/eye.png" width="28" alt="eye" /> **[THREATLENS](https://github.com/Santhosh595/THREATLENS)** | Flask web app that analyses URLs for phishing indicators and returns an explainable, risk-based verdict, including punycode/IDN homograph hosts. | [![CI](https://github.com/Santhosh595/THREATLENS/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/THREATLENS/actions/workflows/ci.yml) · 18 tests |
| <img src="./assets/pixel/scales.png" width="28" alt="scales" /> **[verix](https://github.com/Santhosh595/verix)** | Evidence-first multimodal claim adjudication for insurance damage — visual evidence outranks claim text, with prompt-injection detection and explainable structured decisions. | [![CI](https://github.com/Santhosh595/verix/actions/workflows/ci.yml/badge.svg)](https://github.com/Santhosh595/verix/actions/workflows/ci.yml) · 12 tests |

</details>

<details>
<summary>🧰 <b>Ender Chest — work in progress &amp; contributions</b> (click to open)</summary>
<br />

- **[agent-threat-rules](https://github.com/Santhosh595/agent-threat-rules)** — **Fork** of [Agent-Threat-Rule/agent-threat-rules](https://github.com/Agent-Threat-Rule/agent-threat-rules) (the upstream ATR detection-rule standard for prompt injection, tool poisoning, context exfiltration, MCP attacks). My fork carries 2 commits by me; no contributions merged upstream yet — so: fork, not contributor.
- **[atr-conformance](https://github.com/Santhosh595/atr-conformance)** — Stdlib-only validator and scorer for ATR rule files and labelled observation streams; the conformance companion to the flagship. Has CI (`.github/workflows/ci.yml`).
- **[deblote](https://github.com/Santhosh595/deblote)** — Clean Windows, make old PCs fast again: temp/cache clean, bloatware removal; dry-run by default, restore point first, user files never touched. Has CI (`.github/workflows/test.yml`).
- **[extractor](https://github.com/Santhosh595/extractor)** · **[extractor2](https://github.com/Santhosh595/extractor2)** — Terminal-first automation: an OpenRouter free-model watcher and a daily tech-news digest bot for Telegram, both stdlib-only with encrypted secrets. Both have CI (`.github/workflows/test.yml`).
- **[Supply-Chain-Disruption-Management-OpenEnv-v2.0](https://github.com/Santhosh595/Supply-Chain-Disruption-Management-OpenEnv-v2.0)** — Trained policy checkpoints for the RL disruption environment. No CI workflow.
- **[passkey-security-playbook](https://github.com/Santhosh595/passkey-security-playbook)** — Field guide to where passkeys still fail (synced key ecosystems, recovery flows, MFA bypass) and what organisations should do about it. No CI workflow.
- **[mcpsec](https://github.com/Santhosh595/mcpsec)** — Design and documentation for a static scanner for MCP configurations: hardcoded secrets, over-broad tool permissions, unauthenticated admin tools, permissive transports. *Specification, not yet a tool.* Has CI (`.github/workflows/ci.yml`).
- **[soc-mini-lab](https://github.com/Santhosh595/soc-mini-lab)** — Design for an AI-assisted SOC mini-lab: an LLM agent ingests logs, flags suspicious events and proposes Sigma/YARA-style detections, every action behind a human approval gate and an append-only audit log. *Specification, not yet a tool.* Has CI (`.github/workflows/ci.yml`).

</details>

---

## ⚡ Current focus

- Making AI-agent behavior easier to **observe, correlate, and audit**.
- Building security automation that is **deterministic, explainable, and human-controlled**.
- Turning research ideas into **small, runnable tools** instead of slideware.

---

## ⚔️ Tools & skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,pytorch,linux,git,githubactions,sqlite,vscode&amp;theme=dark&amp;perline=8" alt="Tools: Python, Flask, PyTorch, Linux, Git, GitHub Actions, SQLite, VS Code" />
</p>

`Python` · `Flask` · `PyTorch / reinforcement learning` · `Splunk MCP` · `Linux` · `Git` · `GitHub Actions` · `security automation` · `phishing analysis` · `prompt-injection testing` · `supply-chain auditing`

---

## 🧭 Contact

- **GitHub:** [@Santhosh595](https://github.com/Santhosh595)
- **Email:** [lmjsanthosh.l@gmail.com](mailto:lmjsanthosh.l@gmail.com)
- **All Repositories:** [github.com/Santhosh595?tab=repositories](https://github.com/Santhosh595?tab=repositories)

<p align="center">
  <sub>⛏️ Custom pixel art. Every number above is from that repo's latest CI run — click a badge to see the logs.</sub>
</p>
