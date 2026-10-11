# LLM-OVERVIEW — agent-os
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Agent OS (Khamel83 Edition) is a **spec-driven agentic development framework** — a collection of configuration files, slash commands, subagent definitions, and methodology instructions that transform AI coding assistants (Claude Code, Cursor, Gemini CLI, Ralex) into systematic developers following a structured workflow. It is not a traditional application with a server or database; it is a **developer-tooling overlay** that installs into a target repository and provides:

- **Slash commands** for product analysis, spec creation, task planning, and execution
- **Subagent definitions** for specialized tasks (test-runner, file-creator, git-workflow, context-fetcher, date-checker)
- **Methodology instructions** enforcing a three-phase development lifecycle (Planning → Implementation → Review)
- **Standards documents** for code style, tech stack, and best practices
- **Integration scripts** for Claude Code, Cursor, and Ralex
- **A Python bridge package** (`ralex-integration-package/`) for programmatic interaction with Agent OS projects

The repository itself is the **distribution source** — `install.sh` and `setup-*.sh` scripts copy the appropriate configuration into a user's project. The `homelab.yaml` declares this as a homelab-managed service project in `development` lifecycle with `standby` monitoring state.

## Machine & Host Ownership

No multi-host information is available. The status probe is disabled and `homelab.yaml` lists `host: unknown` and `managed_by: unknown` for the production runtime. This repository runs on the local workstation only (Linux arm64, kernel 6.17.0-1020-oracle).

## What is actually built

### Core Distribution Files

| File | Purpose |
|------|---------|
| `install.sh` | One-command installer; detects target AI tool and copies config |
| `install-khamel83.sh` | Enhanced installer for Khamel83 methodology features |
| `setup.sh` | General setup script |
| `setup-claude-code.sh` | Installs CLAUDE.md configuration for Claude Code |
| `setup-cursor.sh` | Installs .cursorrules configuration for Cursor |
| `homelab.yaml` | Homelab project contract (schema `homelab.project/v1`) |

### Commands (`commands/`)

Five slash commands that define the Agent OS workflow:

- **`analyze-product.md`** — Analyzes the product codebase to build context
- **`create-spec.md`** — Creates a formal specification from requirements
- **`plan-product.md`** — Generates implementation plan from spec
- **`execute-tasks.md`** — Executes planned micro-tasks systematically
- **`khamel83-integration.md`** — Khamel83-specific integration command

### Subagents (`claude-code/agents/`)

Claude Code subagent definitions for specialized tasks. Based on commit history, these include:
- **test-runner** — Runs test suites and reports results
- **file-creator** — Creates new files following project conventions
- **git-workflow** — Handles git operations (branching, committing, PR creation)
- **context-fetcher** — Retrieves project context for other agents
- **date-checker** — Validates date-related logic

### Instructions (`instructions/`)

Two subdirectories:
- **`core/`** — Core Agent OS instructions (spec-driven development workflow)
- **`meta/`** — Meta-instructions for agent behavior and self-improvement

### Standards (`standards/`)

- **`best-practices.md`** — Development best practices
- **`code-style.md`** and **`code-style/`** — Code style guidelines (file + directory)
- **`tech-stack.md`** — Technology stack conventions

### Ralex Integration Package (`ralex-integration-package/`)

A Python package providing programmatic bridge between Ralex (an intelligent automation system) and Agent OS projects:

| Module | Key Classes/Functions | Purpose |
|--------|----------------------|---------|
| `agent_os_bridge.py` | `AgentOSBridge`, `TaskRequest`, `TaskPlan` | Main interface; detects Agent OS projects, plans task execution |
| `context_analyzer.py` | `AgentOSContextAnalyzer` | Analyzes project structure, git context, project state, current spec |
| `methodology_engine.py` | `MethodologyEngine`, `TaskBreakdown` | Applies three-phase methodology; breaks tasks into phases and micro-tasks |
| `pattern_manager.py` | `PatternManager`, `Pattern` | Manages reusable pattern library; finds matching patterns for tasks |
| `integration_examples.py` | `RalexAgentOSIntegration` | Example integration showing lifecycle command handling |
| `agent_os_config.yaml` | — | Configuration for the bridge |
| `agent_os_templates/` | — | Template files for task breakdowns |

**Dependencies** (inferred from imports): `pyyaml`, `dataclasses`, `pathlib`, `subprocess`, `datetime`, `hashlib`, `re`, `asyncio`, `json`, `os`.

**Data models**:
- `TaskBreakdown`: original_task, methodology, phases, micro_tasks, estimated_time, success_criteria
- `TaskRequest`: description, context, preferences
- `TaskPlan`: methodology, phases, estimated_complexity, patterns_available, model_recommendations
- `Pattern`: name, description, task_type, complexity, components, success_rate, usage_count, last_used, template, tags, created_date, updated_date

### Templates (`templates/`)

Empty directory — reserved for future template files.

## Canonical entry points

1. **Installation**: `curl -sSL https://raw.githubusercontent.com/Khamel83/agent-os/main/install.sh | bash`
2. **Claude Code setup**: `setup-claude-code.sh` → produces `CLAUDE.md` in target project
3. **Cursor setup**: `setup-cursor.sh` → produces `.cursorrules` in target project
4. **Ralex integration**: `ralex-integration-package/agent_os_bridge.py` → `AgentOSBridge` class
5. **Homelab contract**: `homelab.yaml` → project metadata and operational config
6. **Documentation index**: `README.md` (per `homelab.yaml` docs.index)

<!-- janitor:brief-provenance
{"body_sha256": "a45049f5b33f7880d3222b04eabcd046bef950935187ba8a14c30ecb5ec026e0", "default_branch": "main", "generated_at": "2026-10-04T11:50:49+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "f549d37b57b822acdc4bdb0d8a2d6164adc6b4aa5c670bcaa44e529f2b40a5f6", "README.md": "3233aeccb14c7671e7abcd26af2f9f7b796f0fd72231f421f9129e777a3cd06d", "homelab.yaml": "9ff650e3a4c452969bdfe16ed319de9c501dab01b7bf902e4254b71be0f0647d", "ralex-integration-package/agent_os_bridge.py": "3034cf653f3b424645b490a29c293780d201c37d34d133fd4452230da198d4cd", "ralex-integration-package/context_analyzer.py": "fd5b06bfb2f30bfffd2edee37233a11abb0ddd4bdc1a05e523bccad20f53f9ae", "ralex-integration-package/integration_examples.py": "1632238417a5edb025423e5fec6557bf5cc634ec4daa824b6a2958733334d209", "ralex-integration-package/methodology_engine.py": "e56389a14608d255fa16e41cedcca5f889183f73bd312c1b5abf23e25ad6f150", "ralex-integration-package/pattern_manager.py": "07d8ce89b7511359c3e971d2808400a6fbdf4b5ff338cf899777158905c01420"}, "lifecycle": "archived", "observed_default_branch_sha": "8cc6fac74a5b1123cc18acf1bc8763424bbb1dff", "origin_repository": "Khamel83/agent-os", "prompt_sha256": "8ecaaf1a85a4a5eb9ae46eb39e0b8d55fce93de79310b8497446f94f2650c7bb", "repository": "Khamel83/agent-os", "repository_id": "R_kgDOPQnIeA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T11:50:00+00:00", "source_sha": "69746a5c73d9a41b83a970ce0945e390beb80a06", "source_status": "local_commit", "visibility": "public"}
-->
