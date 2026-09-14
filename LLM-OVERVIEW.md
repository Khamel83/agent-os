# LLM-OVERVIEW — agent-os
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

`agent-os` is the Khamel83 edition of Builder Methods’ Agent OS: a repository of installation scripts, agent instructions, standards, command workflows, Claude Code agents, and an experimental Python integration package for applying spec-driven development methodology. It is tooling and reusable process configuration rather than an application with an observed web server, database, or deployed API.

The documented methodology divides work into planning, implementation, and review phases, breaks implementation into micro-tasks, and supports reuse of successful patterns. Supported agent environments claimed by `README.md` are Claude Code, Cursor, Gemini CLI, and Ralex. Only Claude Code-specific assets, Cursor setup, generic setup/install scripts, and the Ralex Python package are visible in the supplied tree; no Gemini-specific implementation file is visible.

Repository policy authority is currently absent: no `AGENTS.md` exists. Consult `README.md`, `CONTEXT.md`, command definitions, instructions, standards, and relevant setup scripts for local intent, while treating implementation as the source of truth.

Operational classification from `homelab.yaml`:

- Project ID: `agent-os`
- Kind: `service`
- Lifecycle: `development`
- Owner: `homelab`
- Monitoring state: `standby`
- Production unit name: `agent-os`
- Required and optional dependency inventories: empty
- Health checks: none
- Repair IDs: none
- Secret references: none
- Observation sink: `homelab-api:/observations`
- Evidence policy: `sanitized`

The `service` label is a project contract classification; supplied source does not establish a continuously running service.

## Machine & Host Ownership

No concrete runtime machine or multi-host topology is available. The status probe was disabled, and `homelab.yaml` records the production host and manager as `unknown`.

## What is actually built

### Instruction and workflow layer

The repository’s main product is a collection of Markdown-based agent workflows:

- `commands/analyze-product.md` — product analysis workflow.
- `commands/plan-product.md` — product planning workflow.
- `commands/create-spec.md` — specification creation workflow; commit history indicates integration with a date-checker subagent.
- `commands/execute-tasks.md` — task execution workflow.
- `commands/khamel83-integration.md` — Khamel83-specific integration workflow.
- `instructions/core/` — reusable core instructions.
- `instructions/meta/` — meta-level instructions.
- `standards/best-practices.md` — general development practices.
- `standards/code-style.md` and `standards/code-style/` — code-style guidance and supporting material.
- `standards/tech-stack.md` — technology-selection guidance.
- `claude-code/agents/` — Claude Code subagents. Recent history specifically identifies context-fetcher, test-runner, git-workflow, file-creator, and date-checker roles.
- `templates/` — present but empty in the observed tree; do not assume usable templates are currently shipped there.

These files encode development behavior rather than application runtime behavior. Recent commits show the subagent-driven workflow is established repository functionality, particularly delegated context collection, test execution, Git operations, file creation, and date checking.

### Installation and environment integration

Top-level shell entry points install or configure the workflow assets:

- `install.sh` — public one-command installation target used by the README’s `curl | bash` command.
- `install-khamel83.sh` — Khamel83-edition installer.
- `setup.sh` — general setup entry point.
- `setup-claude-code.sh` — Claude Code integration setup, associated by documentation with `CLAUDE.md`.
- `setup-cursor.sh` — Cursor integration setup, associated by documentation with `.cursorrules`.

The supplied evidence does not include script bodies, so exact destinations, mutation behavior, prerequisites, idempotency, or uninstall behavior are not established here. Inspect each script before running it, especially because the documented installation path executes remote shell content directly.

### Ralex integration package

`ralex-integration-package/` contains Python modules intended to connect Ralex-style automation to Agent OS project context and methodology. Modules use direct sibling imports and appear designed to run from that directory unless the package path is configured manually. No packaging metadata is visible.

#### `agent_os_bridge.py`

This is described as the primary Ralex-facing interface.

Data models:

- `TaskRequest`
  - `description: str`
  - optional `context: Dict`
  - optional `preferences: Dict`
- `TaskPlan`
  - `methodology: str`, documented values including `three-phase`, `simple`, and `complex`
  - `phases: List[Dict]`
  - `estimated_complexity: str`, documented values including `simple`, `medium`, and `complex`
  - `patterns_available: List[str]`
  - `model_recommendations: Dict[str, str]`

`AgentOSBridge` composes:

- `AgentOSContextAnalyzer`
- `MethodologyEngine`
- `PatternManager`

The bridge is intended to detect Agent OS projects and translate task requests into plans using repository context, task methodology, reusable patterns, complexity classification, and model recommendations.

The observed source excerpt contains an apparently unterminated class docstring:

`"""Main bridge between Ralex and Agent OS functionality"`

Verify syntax before treating this module as executable; the supplied evidence does not establish a passing import or test run.

#### `context_analyzer.py`

`AgentOSContextAnalyzer` accepts a project root, stored as `pathlib.Path`, and builds a context dictionary through `get_full_context()`. Observed context fields are:

- `project_root`
- `timestamp`
- `agent_os_structure`
- `git_context`
- `project_state`
- `current_spec`
- a subsequent `next_task...` field whose full name and implementation are truncated in supplied evidence

Internal analyzers visible by call site include:

- `_analyze_agent_os_structure()`
- `_analyze_git_context()`
- `_analyze_project_state()`
- `_find_current_spec()`

Imports establish use of:

- filesystem inspection through `os` and `pathlib`
- JSON handling
- YAML handling through third-party `yaml`/PyYAML
- Git or other process inspection through `subprocess`
- timestamps through `datetime`

This module is local-project introspection code; no remote service or API route is evidenced.

#### `methodology_engine.py`

`MethodologyEngine` converts a task description and optional context into a structured breakdown.

`TaskBreakdown` fields:

- `original_task: str`
- `methodology: str`
- `phases: List[Dict[str, Any]]`
- `micro_tasks: List[str]`
- `estimated_time: str`
- `success_criteria: List[str]`

The engine optionally accepts a templates path and exposes `apply_three_phase_methodology(task_description, context=None)`. The implementation is intended to analyze task complexity and components, then produce phases, micro-tasks, estimates, and success criteria. It imports regular expressions and does not show any external model or network client dependency.

#### `pattern_manager.py`

`PatternManager` provides local pattern recognition, persistence, and reuse. It initializes with a project root, creates an in-memory `patterns_cache`, and invokes `_load_patterns()`.

The `Pattern` data model contains:

- `name`
- `description`
- `task_type`
- `complexity`
- `components`
- `success_rate`
- `usage_count`
- `last_used`
- `template`
- `tags`
- `created_date`
- `updated_date`

Observed implementation dependencies include JSON, filesystem paths, dataclass serialization, timestamps, hashing, and regular expressions. A `find_matching_patterns(task_description, threshold=...)` method is present, but its body and default threshold are not included in the evidence. No database is used or configured in the observed code; pattern storage is file-oriented or in-memory based on imports and initialization.

#### `integration_examples.py`

`RalexAgentOSIntegration` is an asynchronous example adapter rather than an evidenced production service. It:

- creates an `AgentOSBridge`
- records whether the current directory is recognized as an Agent OS project
- exposes `async handle_user_request(user_input)`
- recognizes lifecycle command spellings including `start-project`, `start project`, `resume-project`, and `resume project`
- dispatches recognized lifecycle requests to `handle_lifecycle_command(...)`

The remainder of dispatch behavior is truncated in supplied evidence. The module also directly imports the context analyzer, methodology engine, and pattern manager, demonstrating intended composition.

#### Supporting Ralex assets

- `ralex-integration-package/agent_os_config.yaml` — integration configuration; contents not supplied.
- `ralex-integration-package/agent_os_templates/` — Ralex-specific templates; contents not supplied.
- `ralex-integration-package/INTEGRATION_PLAN.md` — design/planning documentation, not proof of runtime behavior.

### Runtime, APIs, persistence, and dependencies

No HTTP routes, RPC endpoints, message consumers, database tables, migrations, ORM models, or persistent service process are visible in the supplied source. `homelab.yaml` names an observation sink but does not demonstrate code that publishes to it.

Observed Python dependency profile:

- Standard library: `asyncio`, `dataclasses`, `datetime`, `hashlib`, `json`, `os`, `pathlib`, `re`, `subprocess`, and `typing`.
- Third party: PyYAML, imported as `yaml` by `context_analyzer.py`.

No `requirements.txt`, `pyproject.toml`, lockfile, test tree, or CI configuration is visible in the supplied directory tree. Dependency installation and supported Python versions are therefore not established.

### Documentation and project history

- `README.md` — primary user-facing overview and installation documentation.
- `CONTEXT.md` — repository context documentation.
- `KHAMEL83_ENHANCEMENTS.md` — edition-specific enhancement documentation.
- `CHANGELOG.md` — release and feature history.
- `LICENSE` — licensing terms.
- `homelab.yaml` — current machine-readable project ownership and operations contract.
- `LLM-OVERVIEW.md` — derived agent briefing; not policy authority.

Recent history confirms active repository maintenance through the addition of `homelab.yaml` and overview inventory updates. Older commits document the transformation into the Khamel83 edition, cost optimization, professional methodology enhancements, Claude Code setup updates, and staged introduction of specialized Claude Code subagents.

## Canonical entry points

### For users installing Agent OS

```sh
curl -sSL https://raw.githubusercontent.com/Khamel83/agent-os/main/install.sh | bash
```

Canonical source to inspect before use: `install.sh`.

Local alternatives:

```sh
./install.sh
./install-khamel83.sh
./setup.sh
./setup-claude-code.sh
./setup-cursor.sh
```

Exact invocation options are not evidenced; inspect script headers and argument handling first.

### For agents applying repository workflows

Start with the workflow matching the task:

1. Product discovery: `commands/analyze-product.md`
2. Product planning: `commands/plan-product.md`
3. Feature specification: `commands/create-spec.md`
4. Implementation: `commands/execute-tasks.md`
5. Khamel83 integration: `commands/khamel83-integration.md`

Load relevant guidance from `instructions/core/`, `instructions/meta/`, and `standards/`. For Claude Code, use the specialized agents under `claude-code/agents/` where their responsibilities match the task.

### For Python/Ralex integration

Primary facade:

```python
from agent_os_bridge import AgentOSBridge, TaskRequest
```

Context-only entry point:

```python
from context_analyzer import AgentOSContextAnalyzer

context = AgentOSContextAnalyzer(".").get_full_context()
```

Methodology-only entry point:

```python
from methodology_engine import MethodologyEngine

breakdown = MethodologyEngine().apply_three_phase_methodology
