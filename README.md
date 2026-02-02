# TRP-1: Tenx MCP Setup Challenge (VS Code)

## Overview
This repository documents my completion of the TRP-1 MCP Setup Challenge.
The objective was to configure a VS Code development environment with the Tenx MCP Analysis server and to iteratively improve AI coding agent behavior through structured rules and observation.

The challenge evaluates technical comprehension, AI tooling openness, and disciplined engineering practices.

---

## IDE & Tooling
- IDE: Visual Studio Code
- OS: Windows
- AI Assistant: GitHub Copilot (Chat + Agent mode)
- MCP Server: Tenx MCP Analysis (remote HTTP MCP)

---

## Task Summary

### Task 1: MCP Setup
- Configured VS Code to connect to the Tenx MCP Analysis server using a remote HTTP MCP configuration.
- Authenticated successfully via GitHub OAuth.
- Verified MCP tools were available in Copilot Agent mode and active throughout the session.

Relevant files:
- `.vscode/mcp.json`
- Setup documentation in `docs/setup.md`

---

### Task 2: AI Agent Rules Configuration
- Created and iteratively refined a rules file at `.github/copilot-instructions.md`.
- Applied best practices inspired by Boris Cherny’s Claude Code workflow and broader community guidance.
- Tested agent behavior after each rules change and adjusted constraints accordingly.

Relevant files:
- `.github/copilot-instructions.md`
- `docs/rules-changes.md`

---

### Task 3: Documentation & Reflection
- Documented observed agent behavior changes, successes, failures, and insights.
- Focused on how rules influence reasoning patterns, scope control, and collaboration quality.

Relevant files:
- `docs/what-worked.md`
- `docs/what-didnt-work.md`
- `docs/insights.md`

---

## Key Learnings
- Explicit agent rules significantly improve alignment and reduce hallucinations.
- Guardrails and “do not” constraints are more effective than verbose prompts.
- Treating AI agents as collaborators rather than oracles leads to better outcomes.
- The Tenx MCP Analysis server enables non-invasive, high-fidelity evaluation of human–AI interaction.

---

## Repository Structure

```text
.
├── .github/
│   └── copilot-instructions.md
├── .vscode/
│   └── mcp.json
├── docs/
│   ├── setup.md
│   ├── rules-changes.md
│   ├── what-worked.md
│   ├── what-didnt-work.md
│   └── insights.md
└── README.md
