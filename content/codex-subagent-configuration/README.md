# Agent-Executed Codex Configuration: Three Native OpenAI Subagents

Read this entire file, then lead the configuration. The user supplies this document to an Agent; the Agent performs discovery, backup, editing, validation, testing, rollback, and reporting. The user should only need to choose reasoning levels, approve narrowly scoped permission requests, and restart Codex when requested.

Fail visibly on every violated invariant. Never substitute another model, provider, role, reasoning level, or simulated result.

## Target state and recommended defaults

Configure exactly these three explicit custom roles:

| agent_type | model | provider | recommended reasoning | transport |
|---|---|---|---|---|
| `sol_worker` | `gpt-5.6-sol` | `openai` | `max` | native V2 |
| `terra_worker` | `gpt-5.6-terra` | `openai` | `xhigh` | native V2 |
| `luna_worker` | `gpt-5.6-luna` | `openai` | `high` | native V2 |

These reasoning levels are recommendations, not universal requirements. Higher levels can increase latency and resource use. The Agent must let the user choose values supported by the installed model catalog.

Do not add an external model provider. Do not set `agents.default_subagent_model`. Do not change the primary model, primary reasoning effort, authentication, sandbox, approvals, MCP servers, projects, hooks, or unrelated roles.

## Interaction contract

The Agent owns all work that available tools and scoped approvals can perform. Do not instruct the user to copy commands, manually edit TOML/JSON, create directories, or inspect logs merely for the Agent's convenience.

The user owns only these decisions or actions:

1. Confirm the recommended reasoning combination or choose alternatives.
2. Approve a narrowly scoped permission request when the Agent cannot write the active Codex home inside its sandbox.
3. Fully restart Codex after installed configuration changes, if the Agent requests it.

Before the first write, inspect the installed model records and present one compact confirmation such as:

```text
Recommended: Sol=max, Terra=xhigh, Luna=high.
These are adjustable. The installed supported levels are:
- Sol: <levels read from catalog>
- Terra: <levels read from catalog>
- Luna: <levels read from catalog>
Use the recommended combination, or specify replacements for any role?
```

Do not invent the supported-level lists. Read each target model's `supported_reasoning_levels` from the installed catalog. If the user's instruction already explicitly says to use the document defaults, treat that as confirmation and do not ask again. Otherwise, wait for the user's answer before writing.

After confirmation, carry out the remaining steps autonomously. Ask for permission through the environment's approval mechanism only when required; do not ask the user to run the command instead.

## Read-only preflight

Before asking for confirmation:

1. Resolve the active Codex home, normally `~/.codex`.
2. Read applicable workspace instructions.
3. Require readable `config.toml` and `models_cache.json`.
4. Parse and record the current top-level primary model, provider, and reasoning effort. An absent provider means implicit OpenAI.
5. Require exact slugs `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna` in the current model data.
6. Read and report the supported reasoning levels for all three targets.
7. Check the installed Codex CLI schema and current official Codex documentation. If either conflicts with this specification, stop before writing and report the exact conflict.

The model slugs may be entitlement- or rollout-specific. A missing slug or unsupported selected reasoning level is a hard failure, not permission to substitute another value.

## Mandatory backup

After the user confirms the reasoning levels and before the first installed-file write, create and verify:

```text
<codex-home>/backup-openai-subagents-YYYYMMDD-HHMMSS/
```

Back up every existing target:

```text
config.toml
models_cache.json
models-subagents-v2.json
agents/sol-worker.toml
agents/terra-worker.toml
agents/luna-worker.toml
```

Abort if backup creation or verification fails. Report the absolute backup path.

## Native V2 model catalog

Create `<codex-home>/models-subagents-v2.json` from the current `models_cache.json`; never edit the cache directly.

1. Preserve every existing model record and its metadata.
2. For only the three target slugs, set `multi_agent_version` to `v2` when needed.
3. Reject duplicate slugs.
4. Parse the result with a real JSON parser.
5. Require all three targets to report `multi_agent_version = "v2"`.
6. Require each user-selected reasoning level to appear in that model's supported levels.

If the installed CLI rejects a cached record solely because `supports_reasoning_summaries` is absent, add `supports_reasoning_summaries: true` only to records missing that field, reparse once, and preserve all other metadata. Do not invent fallback records.

Set this key at TOML top level, before the first table header:

```toml
model_catalog_json = "<absolute-codex-home>/models-subagents-v2.json"
```

## Role registration

Merge the following tables into the existing user config. Make each description reflect the reasoning level selected by the user:

```toml
[agents.sol_worker]
description = "General-purpose subagent pinned to OpenAI GPT-5.6 Sol with <SOL_REASONING> reasoning effort. Use when the parent explicitly requests the Sol model."
config_file = "agents/sol-worker.toml"

[agents.terra_worker]
description = "General-purpose subagent pinned to OpenAI GPT-5.6 Terra with <TERRA_REASONING> reasoning effort. Use when the parent explicitly requests the Terra model."
config_file = "agents/terra-worker.toml"

[agents.luna_worker]
description = "General-purpose subagent pinned to OpenAI GPT-5.6 Luna with <LUNA_REASONING> reasoning effort. Use when the parent explicitly requests the Luna model."
config_file = "agents/luna-worker.toml"
```

## Role files

Create `agents/sol-worker.toml`:

```toml
name = "sol_worker"
description = "General-purpose subagent pinned to OpenAI GPT-5.6 Sol."
model = "gpt-5.6-sol"
model_provider = "openai"
model_reasoning_effort = "<SOL_REASONING>"
model_catalog_json = "<absolute-codex-home>/models-subagents-v2.json"

developer_instructions = """
You are the GPT-5.6 Sol subagent. Execute the parent agent's task exactly,
respect all applicable workspace instructions, fail visibly on required-step
errors, and return a concise evidence-based result to the parent.
"""
```

Create `agents/terra-worker.toml` and `agents/luna-worker.toml` with the same structure, using their exact role names, descriptions, model slugs, and user-selected reasoning levels.

If the user accepts the recommended defaults, substitute:

```text
<SOL_REASONING>   = max
<TERRA_REASONING> = xhigh
<LUNA_REASONING>  = high
```

Never leave placeholders in installed files.

## Static validation

Before any model call:

1. Parse installed TOML and JSON with real parsers.
2. Confirm the primary model, provider, and reasoning effort exactly match the pre-change values.
3. Confirm the top-level catalog path resolves to the installed catalog.
4. Confirm every role resolves to its exact role file, model, OpenAI provider, selected reasoning level, and V2 record.
5. Confirm only the three requested role registrations were added or changed.
6. Run `codex --strict-config --version` or an equivalent strict-config startup check.

If validation fails, restore the backup immediately, verify the restoration, and report the failure. Do not claim partial success.

## Runtime verification

The Agent should start a fresh Codex process itself. If this requires filesystem or process permission, request narrowly scoped approval through the environment instead of asking the user to execute a command.

Spawn one child for each explicit `agent_type`, using a unique task name and unpredictable exact-response marker. Wait for all three real results.

Verification passes only when child rollout evidence shows the selected reasoning level plus:

| role | model | provider | multi-agent version |
|---|---|---|---|
| `sol_worker` | `gpt-5.6-sol` | `openai` | `v2` |
| `terra_worker` | `gpt-5.6-terra` | `openai` | `v2` |
| `luna_worker` | `gpt-5.6-luna` | `openai` | `v2` |

Require the exact markers and process exit code zero. Model self-reporting or a parent-only summary is not identity evidence.

If the current Codex process loaded configuration before the edit, tell the user to restart Codex once. After restart, continue verification if the environment supports continuation; otherwise give the user one short, explicit restart instruction and state what remains unverified.

## Final report

Report:

1. The selected reasoning level for each role and whether it came from the recommendation or user customization.
2. Absolute backup, catalog, and role paths.
3. Before/after primary settings, confirming they were preserved.
4. Static validation and strict-config results.
5. Runtime model/provider/role/V2/reasoning evidence and exact markers, or the precise remaining restart-dependent verification.
6. Any warnings and rollback status.

Never print credentials. Never report success after a required step fails.
