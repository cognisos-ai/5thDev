<p align="center">
  <img src="./assets/5thdev-github-hero.png" alt="5thDev — Make every agent your best agent" width="100%">
</p>

<p align="center">
  <a href="https://docs.5thdev.ai/"><img src="https://img.shields.io/badge/Docs-docs.5thdev.ai-e0e0e0?style=for-the-badge&color=e0e0e0&labelColor=e0e0e0" alt="Documentation"></a>
  <a href="https://discord.com/channels/1496699350439563347/"><img src="https://img.shields.io/badge/Discord-e0e0e0?style=for-the-badge&logo=discord&logoColor=5865F2&color=e0e0e0&labelColor=e0e0e0" alt="Discord"></a>
  <a href="https://www.cognisos.ai/"><img src="https://img.shields.io/badge/Built%20by-Cognisos-e0e0e0?style=for-the-badge&color=e0e0e0&labelColor=e0e0e0" alt="Built by Cognisos"></a>
</p>

<p align="center">
  <a href="https://5thdev.ai">Website ↗</a> ·
  <a href="https://docs.5thdev.ai">Docs ↗</a> ·
  <a href="#try-the-local-beta">Try Fabric MCP</a> ·
  <a href="https://github.com/cognisos-ai/5thDev/issues">Feedback ↗</a>
</p>

**Make every agent your best agent.**

5thDev gives coding agents persistent project memory, code intelligence and continuity. When you open a fresh conversation, switch agents or return to a project after a week, the context you saved can still be useful: what was decided, why it matters, what changed, and where to pick up next.

Work in 5thDev Studio or connect Fabric to the coding agent you already use.

<p align="center">
  <img src="./assets/5thdev-github-features.png" alt="5thDev project memory, provenance, continuity and governance" width="100%">
</p>

## Get started

| | 5thDev Studio | Fabric MCP beta |
| --- | --- | --- |
| Best for | Managing and reviewing agent work in a visual workspace | Working directly in your terminal or editor |
| Platform | Apple Silicon macOS | Supported macOS and Linux |
| Setup | [Download Studio](https://5thdev.ai/download/studio) | [Install Fabric MCP](#try-the-local-beta) |
| Guide | [Studio Getting Started](https://docs.5thdev.ai/studio/getting-started) | [Fabric MCP Quickstart](https://docs.5thdev.ai/start/quickstart) |

### 5thDev Studio

1. Download and install the signed Mac app from [5thdev.ai](https://5thdev.ai/download/studio).
2. Sign in to 5thDev, open **Settings → Setup**, and create your local Fabric.
3. Connect your coding agent, choose a project and start a workstream.

Use the [External Agents guide](https://docs.5thdev.ai/studio/external-agents) to connect local Claude Code or Codex sessions to Studio's Fabric through Studio's managed setup.

### Try the local beta

You need Node.js **20.18.1 or newer**, a 5thDev account, a compatible coding client and a project on macOS or supported Linux. On Linux, setup requires an unlocked system keyring.

From your project directory:

```bash
npm view @cognisos/fabric-mcp dist-tags --json
npx -y @cognisos/fabric-mcp@beta setup
```

Complete browser sign-in if requested and let indexing finish. Then run:

```bash
npx -y @cognisos/fabric-mcp@beta doctor
```

Restart your coding client and open a fresh conversation. Confirm that the Fabric connector is connected. See the [Quickstart](https://docs.5thdev.ai/start/quickstart) for supported platforms, troubleshooting and a cross-session memory check.

### Fabric Agent plugin (optional)

Fabric Agent adds workflow guidance for memory, continuity and evidence review to the existing authenticated Fabric MCP connector. Complete the MCP setup first.

**Claude Code**

```bash
claude plugin marketplace add cognisos-ai/5thDev
claude plugin install fabric-agent@5thdev
```

**Codex**

```bash
codex plugin marketplace add cognisos-ai/5thDev
codex plugin add fabric-agent@5thdev
```

**Cursor** (repository candidate)

Open **Customize → From GitHub Repository**, enter `https://github.com/cognisos-ai/5thDev`, and install `fabric-agent` at user or project scope.

Start a fresh session after installation. These are repository-distributed packages. Client marketplace approval and hook execution are subject to the installed client and package. Optional Fabric Agent lifecycle observation is off by default and records only allowed event metadata when enabled.

[Plugin guide](https://docs.5thdev.ai/integrations/fabric-agent-plugin) · [Claude Code](https://docs.5thdev.ai/integrations/claude-code) · [Codex](https://docs.5thdev.ai/integrations/codex) · [Cursor](https://docs.5thdev.ai/integrations/cursor)

## What you can do

| Workflow | Ask your agent |
| --- | --- |
| Remember a decision | “Save why we chose cursor-based pagination for this API, with the relevant sources.” |
| Resume work | “Recall the previous handoff for this project. What was completed and what should we do next?” |
| Understand code | “Find the authentication check and explain its dependencies and the tests we should run before changing it.” |
| Correct context | “The deployment window changed to Friday. Update the previous decision and identify which record it replaces.” |
| Review evidence | “Show the checks that actually ran, the results and any remaining uncertainty.” |

Try this yourself: save a non-sensitive fact in a test project, close your conversation and ask for the same fact in a new session. If you have two supported agents connected to that Fabric, try the same question in the other agent. [More workflows](https://docs.5thdev.ai/use-cases).

## How 5thDev works

Your agent can retrieve relevant project knowledge, use code intelligence to understand the current checkout, and save useful decisions and handoffs as it works. Over time, the next session has access to context that would otherwise have to be reconstructed.

- **Fabric** preserves project memory, including decisions, facts, corrections and handoffs.
- **Fractal** provides the memory and continuity capabilities available to connected agents.
- **Code intelligence** helps agents find the relevant code, understand relationships and assess potential impact.
- **5thDev Studio and agent integrations** provide access to these capabilities through your development workflow.

Local project memory and indexing run on your machine. Sign-in, enabled telemetry and explicit sharing can involve online services. Your coding agent and its provider also have their own permissions and data handling.

[Read how 5thDev works](https://docs.5thdev.ai/start/how-fabric-fits).

## Product availability

| Experience | Availability |
| --- | --- |
| 5thDev Studio | Public signed Apple Silicon Mac app |
| Fabric MCP | Account-gated public beta |
| Fabric Agent | Repository-distributed plugin for Fabric MCP |
| Standalone 5thDev engine | Private Apple Silicon preview |
| Shared Fabric and team coordination | In development and private qualification |

Shared Fabric is designed for approved, permissioned team knowledge across people and agents. The broader coordination experience is designed to help agents hand off assignments and report outcomes. The current public Fabric MCP beta has a limited explicit package-sharing workflow where enabled for an account. See [Product availability](https://docs.5thdev.ai/start/availability).

## Feedback and support

- [Documentation](https://docs.5thdev.ai/) for installation, supported clients and feature usage.
- [Clean-machine validation](./docs/clean-machine-validation.md) for a repeatable beta setup check.
- [GitHub issues](https://github.com/cognisos-ai/5thDev/issues) for setup problems and product feedback. Include your package version, OS, agent, failing stage and sanitized diagnostic output. Keep credentials, private source and personal information out of issue reports.
- [Support](./SUPPORT.md) and [Security policy](./SECURITY.md) for private assistance and sensitive reports.
- [Studio releases](https://github.com/cognisos-ai/fabric-studio-releases/releases) and [Fabric MCP releases](https://www.npmjs.com/package/@cognisos/fabric-mcp) for official distribution.

This repository is the public product home and distribution point for repository plugins. The 5thDev production engine and infrastructure are proprietary.

---

<p align="center">
  Built by <a href="https://5thdev.ai">5thDev</a> · © 2026 Cognisos, Inc. All rights reserved.
</p>
