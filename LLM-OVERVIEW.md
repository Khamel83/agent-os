<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=ef091c3a4ff4ab5407f1fc620b948f222f90a44422a281cfe68a77af3d36cd9d managed=b934335cb1b15a11f8bb743f2571c15bbe8c1b53b2789881bb2ad2766010b2fc -->
# LLM-OVERVIEW — agent-os
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

`agent-os` (specifically the Khamel83 Edition) is a spec-driven agentic software development framework and workflow layer built on top of Brian Casel's Builder Methods Agent OS. It provides structured markdown instructions, modular subagent definitions, and methodology templates to guide AI coding assistants (Claude Code, Cursor, Gemini CLI, and Ralex) through disciplined product planning, spec generation, test-driven development (TDD) execution, and codebase auditing. 

The Khamel83 extension layer enhances upstream Agent OS with systematic project lifecycle management (start/resume/end workflows), a three-phase development methodology (planning, micro-task implementation, review), cost-optimization strategies using model routing (via LiteLLM), pattern caching, and automation bridging via Ralex.

## Machine & Host Ownership

- **Local Checkout**: Located at `/Volumes/2TB_SSD/GitHub/agent-os` on an external storage volume.
- **Git Context & Remote**: Origin repository is tracked as `Khamel83/agent-os` (with upstream lineage from `buildermethods/agent-os`). Active base is `origin/main` (latest commit subjects indicate project contract updates for homelab environments).
- **Environment & Hosting**: Configured for multi-host usage across local development setups and remote nodes (including homelab / OCI infrastructure referenced in workspace configs).
- **Runtime Status**: No background daemons, servers, or active production runtimes are evidenced as currently running.

## What is actually built

- **Core Instruction System (`instructions/core/`, `instructions/meta/`)**:
  - `pre-flight.md`: Centralized validation instruction enforcing mandatory subagent delegation and execution protocols.
  - `plan-product.md`: Product bootstrapping workflow that generates documentation under `.agent-os/product/` (`mission.md`, `mission-lite.md`, `tech-stack.md`, `roadmap.md`, `decisions.md`).
  - `create-spec.md`: Detailed specification pipeline creating `.agent-os/specs/YYYY-MM-DD-<spec-name>/` folders with `spec.md`, condensed `spec-lite.md`, `sub-specs/technical-spec.md`, optional `database-schema.md` / `api-spec.md`, and `tasks.md`.
  - `execute-tasks.md` & `execute-task.md`: Multi-task orchestrator and per-task TDD execution loop handling test writing, code implementation, test verification, git commits, PR generation, and roadmap progress tracking.
  - `analyze-product.md`: Codebase onboarding workflow that analyzes existing code structures and dependencies to generate tailored Agent OS product documentation.
- **Claude Code Subagents (`claude-code/agents/`)**:
  - `context-fetcher.md`: Specialized agent using Read, Grep, and Glob to conditionally retrieve minimal document sections without token bloat.
  - `date-checker.md`: Determines the current date (`YYYY-MM-DD`) via temporary filesystem timestamp creation (`.agent-os/specs/.date-check`).
  - `file-creator.md`: Scaffolds directories and instantiates boilerplate markdown templates.
  - `git-workflow.md`: Manages isolated feature branch creation, conventional commit staging, pushing, and pull request drafting.
  - `test-runner.md`: Runs specified task tests or full test suites, parsing test outcomes and providing diagnostic failure summaries without modifying code.
- **Khamel83 Enhancements & Cost Optimization (`templates/.khamel83/`, `commands/khamel83-integration.md`, `KHAMEL83_ENHANCEMENTS.md`)**:
  - **Three-Phase Development Model**: Allocates high-capability models to architectural planning, lower-cost models to discrete implementation micro-tasks, and fast models to test verification/review.
  - **Project Lifecycle Templates (`templates/.khamel83/project-lifecycle/`)**: Standardized workflows for `start-project.md`, `resume-project.md`, and `end-project.md`.
  - **Methodology Templates (`templates/.khamel83/methodology/`)**: Structured task decomposition (`task-breakdown.md`) and efficiency tracking (`productivity-tracker.md`).
  - **Pattern Caching & Model Routing**: Configuration structures (`litellm-config.yaml`) and cached pattern storage (`.khamel83/cache/` or `.project/patterns/`) to reduce repetitive planning costs.
  - **Command Extensions**: Workflows for `/optimize-costs`, `/cost-report`, and `/pattern-cache`.
- **Ralex Integration Package (`ralex-integration-package/`)**:
  - Automation scripts including `agent_os_bridge.py`, `context_analyzer.py`, `methodology_engine.py`, `pattern_manager.py`, and `model_routing_rules.py` connecting Agent OS specifications directly to Ralex automation pipelines.
- **Client Configuration Files**:
  - Root assistant entry points: `CLAUDE.md` (Claude Code), `.cursorrules` (Cursor), and `GEMINI.md` (Gemini CLI).

## Canonical entry points

- **Installation & Scaffolding**:
  - `curl -sSL https://raw.githubusercontent.com/Khamel83/agent-os/main/install.sh | bash`
  - `install-khamel83.sh` (enhancement layer setup)
  - `setup-claude-code.sh` (copies specialized agents to `~/.claude/agents/`)
- **Core Workflow Instructions**:
  - Product Planning: `@~/.agent-os/instructions/core/plan-product.md` (or `commands/plan-product.md`)
  - Spec Authoring: `@~/.agent-os/instructions/core/create-spec.md` (or `commands/create-spec.md`)
  - Task Execution: `@~/.agent-os/instructions/core/execute-tasks.md` (or `commands/execute-tasks.md`)
  - Codebase Onboarding: `@~/.agent-os/instructions/core/analyze-product.md` (or `commands/analyze-product.md`)
- **Lifecycle & Methodology Entry Points**:
  - Start Project: `templates/.khamel83/project-lifecycle/start-project.md`
  - Resume Project: `templates/.khamel83/project-lifecycle/resume-project.md`
  - End Project: `templates/.khamel83/project-lifecycle/end-project.md`
  - Cost Optimization Hooks: `commands/khamel83-integration.md`
- **Automation & Bridge Entry Points**:
  - Ralex Integration: `ralex-integration-package/INTEGRATION_PLAN.md` and `ralex-integration-package/agent_os_bridge.py`
<!-- janitor:end:overview -->
