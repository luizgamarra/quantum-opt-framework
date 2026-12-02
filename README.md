# Quantum Opt Framework

> **Status: early stage. The framework code is not written yet.** This repository holds the design and the roadmap. Code will be added step by step, with tests, starting from the scripts of ten simulated mini-projects from my master's research. Nothing here has run on real quantum hardware, and we make no claim of quantum advantage.

*Português: [README.pt-BR.md](README.pt-BR.md)*

## Why this exists
Quantum optimization has a big promise. Today it is hard to use, hard to compare and hard to check. Each new problem needs a hand-made translation, small choices change the results a lot, and quantum results rarely sit next to a strong classical solver. And then there is the error: in my own noise simulations, from 120 locations the chance of a run with no errors was zero. Almost nobody can tell you what it would cost to beat that error for a real application circuit.

## The vision: a bridge
[MiroFish](https://github.com/666ghj/MiroFish) made multi-agent simulation something anyone can run from a plain description. **We want to do that for quantum optimization, with proof built in.**

This framework aims to be the bridge between:
- **people who have hard problems** (cities, companies, researchers, students),
- **the AI agents that already write their code**, and
- **quantum hardware.**

You (or your AI coding assistant) describe a problem. The framework **translates** it, **chooses the path** (classical, quantum or hybrid), **shows the real cost** (including error correction) and **proves** what it did with a receipt anyone can reproduce. When quantum is not worth it yet, it says so.

How agents fit in (design): every SDK action is described as a JSON Schema tool, so any LLM with tool calling can use it, and the built-in assistant (layer 7) works with swappable providers (Claude, OpenAI, Grok or a local model). The LLM only asks; the framework executes, and spending or real hardware always needs a human OK. An MCP server is a possible later extension.

The first brick is a QEC-cost estimator proposed to [Deltakit](https://github.com/Deltakit/deltakit): [LINK PENDENTE — Deltakit issue].

## Seven layers (design)
| # | Layer | Question it answers | Planned input → output |
|---|---|---|---|
| 1 | Domain | What is the problem? | data + rules → canonical instance (JSON/YAML with a schema) |
| 2 | Compilation | How do we write it for each machine? | instance → MILP, QUBO, Ising/Hamiltonian (incl. higher order), circuit (OpenQASM 3) |
| 3 | Router | Is quantum worth trying? | models + budget → execution plan (classical, quantum or hybrid, with the reason) |
| 4 | Backends | Who runs it? | plan → raw results (HiGHS, heuristics, NumPy, Qiskit Aer; hardware only with explicit approval) |
| 5 | Verification & benchmark | Is it right? Was it fair? | results → independent check, classical baseline, receipt |
| 6 | SDK, CLI, API | How do I use it? | Python library first |
| 7 | Chat assistant | Can you explain and guide me? | explains and suggests; acts only after the user says OK; swappable LLM provider; never writes a number that is not in a receipt |

Planned modules include a **constraint-preserving mixer and penalty catalog** and a **QEC-cost module** (code distance and physical-qubit estimates for application circuits, proposed to Deltakit: [LINK PENDENTE — Deltakit issue]).

## Principles
1. The classical solver is the ruler, always on.
2. Every arrow has a test.
3. Each constraint lives where it is cheapest (mixer, penalty or classical side).
4. Negative results are results.
5. Numbers only come from receipts.
6. Spending and real hardware only with explicit human approval.
7. Explaining is part of the product.

## Current status (honest)
**Already exists (outside this repo, being prepared for release):**
- Ten mini-projects, all simulated (urban MIS, IoT gateways, public portfolio, routing/CVRPTW, Hamiltonians and observables, mixers, penalties and repair, noise and hardware with fake IBM backends, warm start, hybrid column generation), each with a report, code and tests.
- A catalog of 280+ Hamiltonian formulation cards, with IDs checked by script against arXiv and Crossref.
- What they show so far (ideal simulator): putting the constraint into the mixer raised QAOA's chance of finding the optimum from 12.5% to 92.6% on an urban MIS case. In every size tested, the classical solver (HiGHS) still won.

**Not done yet:** the framework library itself, the router, the chat assistant, any public benchmark campaign.

## Roadmap (phases F0–F6; dates to be defined)
| Phase | Deliverables | Milestone |
|---|---|---|
| F0 Alignment | project portrait; literature review; this architecture approved | G1: scope approved |
| F1 Foundations & contract | fundamentals notebook; teaching MIS example; reproduce existing scripts; scientific contract v1 | G2: protocol validated |
| F2 Framework core | layers 1, 2 and 5 for MIS; Qiskit adapter; QAOA pilot with ablations; public MIS benchmark; SDK actions described in JSON Schema | G3: equivalence and reproduction checked |
| F3 Generalization | IoT gateways, public portfolio and routing as plug-ins; mixer catalog; rule-based router v1 | each case passes equivalence tests |
| F4 Noise, backends, interface | small-scale noise; minimal SDK + CLI; chat assistant v1 (no spending) | end-to-end demo; G3b |
| F5 Campaign | frozen comparison campaign (instances, seeds, budgets), run and audited | G4: resources approved |
| F6 Writing & release | results, reproduction package, documentation | G5/G6 |

## Planned layout
```
docs/                    architecture and roadmap
src/quantum_opt_framework/   library (empty for now)
examples/                notebooks (to come)
tests/                   tests (to come)
```

## Author
Luiz Felipe Gamarra — electrical engineer (PUCPR) and master's student in the PPGCIS program at PUCPR, Brazil. GitHub: [@luizgamarra](https://github.com/luizgamarra)

## License
Apache License 2.0 — see [LICENSE](LICENSE).
