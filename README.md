# Ordo Profectus — Harness

A portable agent harness for a professional development system that maps changes in the technology landscape onto the user's profile and goals. Stage 3 is adaptive technical mentoring: an engineering problem, mastery of mechanisms, a decision by the user, delegation, and evidence. The repository contains shared components only and **holds no personal data**.

The system has two layers:

| Layer | Location | Contents |
|---|---|---|
| Harness | this Git repository | Instructions, architecture, shared criteria and algorithms, contracts, processes, technical decisions |
| Personal store | Obsidian Vault at `OBSIDIAN_VAULT_PATH` | Profile, competencies, goals and constraints, Q&A answers, sources, radar, cycles, state, decision log |

For details, see [`docs/architecture.md`](docs/architecture.md).

## Repository structure

| Path | Contents |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Operational instructions, Vault checks, trust boundaries, Stage 2 and Stage 3 mentoring protocols |
| [`docs/architecture.md`](docs/architecture.md) | Concept, layer separation, data ownership, failure behavior |
| [`criteria/decision-criteria.md`](criteria/decision-criteria.md) | Single decision algorithm: outcomes, rings, G/Z/P, lifecycle |
| [`radar/README.md`](radar/README.md) | Radar contract: rings, record schema, cycle process |
| [`learning/README.md`](learning/README.md) | Adaptive Learning Agent contract: mentoring, engineering problems, evidence, milestones |

Personal files (`profile/`, `radar/entries.md`, `radar/cycles.md`, `learning/plan.md`, `learning/log.md`, `state/`, `sources/`) live only in the Vault.

## Getting started

1. Set the absolute path to the Vault:

   ```bash
   # PowerShell
   $env:OBSIDIAN_VAULT_PATH = "D:\path\to\vault"
   # bash
   export OBSIDIAN_VAULT_PATH="/d/path/to/vault"
   ```

2. Open the Vault directory in Obsidian. No plugins are required: the files are plain Markdown.
3. A new agent session reads [`AGENTS.md`](AGENTS.md), checks `OBSIDIAN_VAULT_PATH`, and starts with `Dashboard.md` and `state/status.md` in the Vault.

If `OBSIDIAN_VAULT_PATH` is unset or the Vault is unreachable, the agent must stop with an explicit error. No alternative store is created inside the repository.

## Status

The current stage, next step, and blockers live in the Vault `state/status.md`. Status is deliberately not duplicated in the repository.

## Security

- Personal data is never committed. Before every commit, run the leak check described in [`AGENTS.md`](AGENTS.md) § Verification.
