# LLM-OVERVIEW — agent-os
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Agent OS (Khamel83 Edition) is a spec-driven development framework and agentic workflow toolkit based on Brian Casel's Agent OS. It structures AI agent interactions into a three-phase software lifecycle (Planning, Implementation, and Review) with pattern reuse, subagent delegation, and task breakdown mechanisms. It targets multiple AI execution environments—primarily Claude Code, Cursor, Gemini CLI, and Ralex automation bridges. In the homelab ecosystem, it is registered under `homelab.yaml` as an active service project currently in the `development` lifecycle.

## Machine & Host Ownership
No multi-host information is available; `homelab.yaml` records the production host as `unknown` (managed by `unknown`, unit `agent-os`) with monitoring in `standby`, and live status probes are disabled.

## What is actually built
The repository consists of modular Python integration packages, shell setup scripts, markdown command protocols, and agent instruction sets. It does not run standalone HTTP/REST network servers or database engines; data state is maintained via filesystem configurations, templates, and YAML schemas.

- **Homelab Project Specification (`homelab.yaml`)**:
  - Schema: `homelab.project/v1`.
  - Service metadata: ID `agent-os`, lifecycle `development`, owner `homelab`.
  - Observability & Secrets: Event sink `homelab-api:/observations` (sanitized policy), secret broker consumer `agent-os`. Documentation index points to `README.md` and operations manual to `docs/OPERATIONS.md`.

- **Ralex Integration Package (`ralex-integration-package/`)**:
  - `agent_os_bridge.py`: Core orchestrator defining data models `TaskRequest` (`description`, `context`, `preferences`) and `TaskPlan` (`methodology`, `phases`, `estimated_complexity`, `patterns_available`, `model_recommendations`). Hosts `AgentOSBridge` to bridge external AI pipelines into Agent OS projects.
  - `context_analyzer.py`: Hosts `AgentOSContextAnalyzer`. Inspects project root structure, git context, project state, active specs, and pending tasks via `get_full_context()`.
  - `methodology_engine.py`: Defines data model `TaskBreakdown` (`original_task`, `methodology`, `phases`, `micro_tasks`, `estimated_time`, `success_criteria`). Hosts `MethodologyEngine` to enforce systematic three-phase decomposition.
  - `pattern_manager.py`: Defines data model `Pattern` (`name`, `description`, `task_type`, `complexity`, `components`, `success_rate`, `usage_count`, `last_used`, `template`, `tags`, timestamps). Hosts `PatternManager` for pattern caching, matching, and scoring.
  - `integration_examples.py`: Houses `RalexAgentOSIntegration` providing asynchronous lifecycle routing (`handle_user_request`) for commands such as `start-project` and `resume-project`.
  - Configuration & Templates: `agent_os_config.yaml`, `INTEGRATION_PLAN.md`, and reusable template structures in `agent_os_templates/`.

- **Command Protocols (`commands/`)**:
  - Markdown-based workflow specifications: `plan-product.md` (high-level discovery), `analyze-product.md` (system analysis), `create-spec.md` (spec generation invoking subagents), `execute-tasks.md` (micro-task loop), and `khamel83-integration.md` (methodology hooks).

- **Claude Code Subagent Architecture (`claude-code/`)**:
  - Specialized delegated subagents: `date-checker` (temporal validation for specs), `file-creator` (safe workspace generation), `git-workflow` (version control tasks), context fetcher (workspace reading), and `test-runner` (automated test execution).

- **Standards & Instruction Modules (`instructions/`, `standards/`)**:
  - `instructions/core/` and `instructions/meta/`: Base execution rules, agent boundaries, and prompt directives.
  - `standards/`: Best practices and coding conventions defined in `best-practices.md`, `code-style.md`, and `tech-stack.md`.

- **Environment Provisioning (`*.sh`)**:
  - `install.sh` / `install-khamel83.sh`: Bootstrap and installation entry points.
  - `setup-claude-code.sh`, `setup-cursor.sh`, `setup.sh`: Automated configuration writers for tool-specific instruction files (`CLAUDE.md`, `.cursorrules`, `GEMINI.md`).

## Canonical entry points
- **Bootstrap & Installation**: `install.sh` and `install-khamel83.sh` executed via Bash.
- **Client Configuration Setup**: `setup.sh`, `setup-claude-code.sh`, and `setup-cursor.sh` for configuring agent workspaces.
- **Python Integration API**:
  - Main bridge: `ralex-integration-package/agent_os_bridge.py` (`AgentOSBridge`).
  - Context extraction: `ralex-integration-package/context_analyzer.py` (`AgentOSContextAnalyzer.get_full_context`).
  - Async request handling: `ralex-integration-package/integration_examples.py` (`RalexAgentOSIntegration.handle_user_request`).
- **Workflow Execution**: Markdown command specifications in `commands/` (`create-spec.md`, `execute-tasks.md`, `plan-product.md`).
- **Homelab Contract**: `homelab.yaml` read by platform orchestration tooling.
