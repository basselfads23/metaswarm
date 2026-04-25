<p align="center">
  <img src="https://raw.githubusercontent.com/dsifry/metaswarm/main/docs/logo.png" width="120" />
</p>

<h1 align="center">metaswarm</h1>

<p align="center">
  <strong>Multi-agent orchestration framework for Gemini CLI</strong>
</p>

---

**metaswarm** is a self-improving multi-agent orchestration framework for Gemini CLI. Coordinate 18 specialized AI agents and 18 orchestration skills through a complete software development lifecycle, from issue to merged PR.

## Features

- **18 specialized agent personas** (Researcher, Architect, Coder, Security Auditor, PR Shepherd, etc.)
- **Structured 9-phase workflow**: Research → Plan → Design Review Gate → Work Unit Decomposition → Orchestrated Execution → Final Review → PR Creation → PR Shepherd → Closure & Learning
- **4-Phase Orchestrated Execution Loop**: Each work unit runs through IMPLEMENT → VALIDATE → ADVERSARIAL REVIEW → COMMIT.
- **Parallel Design Review Gate**: 5 specialist agents review designs before implementation.
- **Git-native task tracking**: Uses [BEADS](https://github.com/steveyegge/beads) (`bd` CLI) for issue/task management.
- **Test-First Always**: TDD is mandatory, not optional.

## Install

Install via Gemini CLI:

```bash
gemini extensions install https://github.com/dsifry/metaswarm.git
```

Then run `/metaswarm:setup` in your project.

## Usage

Run `/metaswarm:start-task` and describe what you want built.

```text
/metaswarm:start-task Add a webhook system with retry logic.
```

## Requirements

- Gemini CLI
- Node.js 18+
- [BEADS](https://github.com/steveyegge/beads) CLI (`bd`) v0.40+ (recommended)
- GitHub CLI (`gh`) (recommended)

## License

MIT
