# LLM-OVERVIEW — agent-os
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Agent OS (Khamel83 Edition) is a spec-driven development methodology, prompt instruction set, and tool integration suite designed to govern AI coding agents across multiple execution environments (Claude Code, Cursor, Gemini CLI, and Ralex). Originating from Brian Casel's Agent OS, this enhanced edition provides structured agent governance through procedural markdown directives (commands, instructions, standards, templates) coupled with an automated Python bridge package (`ralex-integration-package`) that enforces a three-phase development lifecycle (Planning, Micro-Task Implementation, and Review QA) alongside pattern recognition and context analysis. In the homelab registry, it is classified under schema `homelab.project/v1` as a service project in the `development` lifecycle state.

## Machine & Host Ownership
There is no multi-host information available in the repository; `homelab.yaml` defines a single service unit (`agent-os`) under owner `homelab` with production host and manager listed as `unknown`, monitoring in `standby`, and health/observability routed through `homelab-api`.

## What is actually built
- **Python Integration Engine (`ralex-integration-package/`)**: An automation library providing programmatic interaction between external agent orchestrators (such as Ralex) and Agent OS workspaces:
  - `agent_os_bridge.py`: Core orchestrator exposing `AgentOSBridge`. Uses dataclasses `TaskRequest` (fields: `description`, `context`, `preferences`) and `TaskPlan` (fields: `methodology`, `phases`, `estimated_complexity`, `patterns_available`, `model_recommendations`) to assess project structures, estimate task complexity, recommend models, and coordinate planning.
  - `context_analyzer.py`: Defines `AgentOSContextAnalyzer` to programmatically inspect project root directories (`Path(project_root)`). Gathers full context via `get_full_context()` including `agent_os_structure` (`_analyze_agent_os_structure()`), git state (`_analyze_git_context()`), project status (`_analyze_project_state()`), and active spec discovery (`_find_current_spec()`).
  - `methodology_engine.py`: Defines `MethodologyEngine` and dataclass `TaskBreakdown` (fields: `original_task`, `methodology`, `phases`, `micro_tasks`, `estimated_time`, `success_criteria`). Applies the three-phase methodology (`apply_three_phase_methodology`) to break down complex tasks into sequential micro-tasks with clear acceptance criteria.
  - `pattern_manager.py`: Defines `PatternManager` and dataclass `Pattern` (fields: `name`, `description`, `task_type`, `complexity`, `components`, `success_rate`, `usage_count`, `last_used`, `template`, `tags`, `created_date`, `updated_date`). Indexes, stores, and hashes reusable architectural patterns via `find_matching_patterns` using a local pattern cache (`patterns_cache`).
  - `integration_examples.py`: Reference implementation (`RalexAgentOSIntegration`) showing async lifecycle command dispatch (`handle_user_request`) for commands like `start-project` and `resume-project`.
  - Supporting package resources: Configuration file `agent_os_config.yaml`, planning documentation `INTEGRATION_PLAN.md`, and project templates in `agent_os_templates/`.
- **Agent Governance & Command Directives**:
  - `commands/`: Markdown procedural execution specifications: `plan-product.md` (architecture and planning), `create-spec.md` (spec generation), `execute-tasks.md` (micro-task implementation), `analyze-product.md` (codebase context evaluation), and `khamel83-integration.md`.
  - `claude-code/`: Specialized subagent configurations designed to reduce token usage and isolate concerns, including `date-checker`, `file-creator`, `git workflow`, `context fetcher`, and `test-runner`.
  - `instructions/`: Directives organized into `core/` operational logic and `meta/` instructions.
  - `standards/`: Architectural and coding constraints (`best-practices.md`, `code-style.md`, `code-style/`, and `tech-stack.md`).
  - `templates/`: Scaffolding templates for specifications and task tracking.
- **Environment Setup & Automation Scripts**:
  - `install.sh` / `install-khamel83.sh`: Root curl-to-bash installation scripts for bootstrapping Agent OS into any project.
  - `setup.sh`, `setup-claude-code.sh`, `setup-cursor.sh`: Environment-specific configuration scripts generating target agent profiles (`CLAUDE.md`, `.cursorrules`, and `GEMINI.md`).
- **Homelab Contract**:
  - `homelab.yaml`: Implements `homelab.project/v1` metadata with project ID `agent-os`, lifecycle `development`, owner `homelab`, service unit `agent-os`, event sink `homelab-api:/observations`, and references to `README.md` and `docs/OPERATIONS.md`.

## Canonical entry points
- `install.sh` / `install-khamel83.sh`: Primary shell entry points for single-command repository installation and environment configuration.
- `setup.sh`, `setup-claude-code.sh`, `setup-cursor.sh`: Shell bootstrapping entry points generating agent rule files (`CLAUDE.md`, `.cursorrules`, `GEMINI.md`) in target codebases.
- `ralex-integration-package/agent_os_bridge.py`: Main Python API entry point exposing `AgentOSBridge` for programmatic context analysis, task planning, and methodology enforcement.
- `ralex-integration-package/integration_examples.py`: Async integration entry point (`RalexAgentOSIntegration.handle_user_request`) for handling project lifecycle actions (`start-project`, `resume-project`).
- `commands/`: Operational entry points for AI agents executing specific development phases (`plan-product.md`, `create-spec.md`, `execute-tasks.md`, `analyze-product.md`).
- `homelab.yaml`: Configuration contract entry point for the Homelab service catalog and health monitor.
