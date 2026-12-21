---
trigger: model_decision
description: "Read ONLY when a pstack skill (/poteto-mode, /arena, /interrogate, /pstack-swarm, /architect, /setup-pstack, etc.) is active in this conversation. Defines pstack per-role models and Antigravity worker execution rules."
---

# pstack Model and Worker Rules (Antigravity)

**Scope.** This file uses `trigger: model_decision` so Antigravity loads it only when a pstack skill is active. Do not apply it to unrelated chats.

## Configuration lookup order (drop-in override)

1. **User override (highest priority):** Read `~/.gemini/config/rules/pstack-models.md` if it exists (loaded automatically as a user rule with `trigger: always_on`). `/setup-pstack` writes your personal model choices there — inside `~/.gemini/config/rules/` and outside the plugin directory — so Antigravity can always read it and reinstalling or updating this plugin never overwrites your configuration.
2. **Plugin defaults (fallback):** For any role without a line in `~/.gemini/config/rules/pstack-models.md`, use the default role lines below.

Never edit this plugin file directly to save personal model preferences; run `/setup-pstack` or edit `~/.gemini/config/rules/pstack-models.md` instead.

## Default role lines

Format: `<role>: <entry>[, <entry>...]`. Each `<entry>` is one of:

- **Paseo provider-qualified target (preferred in Paseo MCP sessions):** `<provider>/<model>[@<effort>]` (for example, `codex/gpt-6.2-astra@xhigh`, `claude/claude-opus-5-5@xhigh`, `claude/claude-fable-5-2@high`, `antigravity/gemini-4-neon@xhigh`). `<provider>` is an available Paseo provider from `list_providers`, `<model>` is a verified model ID from `list_models(provider)` or `list_profiles`, and the optional `@<effort>` is a supported `thinkingOptionId` at `xhigh` or below.
- **Antigravity built-in `swarm` slug (pure Antigravity / fallback):** `<model-slug>` with no `/` (for example, `gemini-4-neon-xhigh`, `claude-opus-5-5-high`) confirmed via `swarm{action:"models", all:true}` or `agy models`.
- **Aliases:** `inherit-parent` and `auto` run the role on the current parent session model (omit `model` on built-in `swarm`, or reuse the parent's provider/model in Paseo MCP).

Tool and path mappings live in `docs/harness/antigravity.md` inside this plugin.

```
# pstack default model configuration (zero-config baseline).
# Run /setup-pstack to detect your available Paseo MCP providers/profiles
# (`list_profiles` / `list_providers` / `list_models`) and Antigravity models
# (`swarm{action:"models", all:true}` / `agy models`), and write personalized
# multi-vendor lines to ~/.gemini/config/rules/pstack-models.md.
# defaults: 3
# budget: large (xhigh)
# Optional temporary pause filter (uncomment to hard-block providers/models across all roles, panels, and fallbacks):
# disabled: claude
design and plan (architect, multi-phase-plan): inherit-parent
judgment and prose: inherit-parent
feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
pstack-swarm workers: inherit-parent
arena runners: inherit-parent, inherit-parent
interrogate reviewers: inherit-parent, inherit-parent
arena cross-judge pool: auto
```

- **Zero-config baseline.** Out of the box, every role uses `inherit-parent` / `auto` so the plugin works in any Antigravity or Paseo setup regardless of entitlements. Run `/setup-pstack` to pin specific Gemini, Claude, or OpenAI/GPT targets (including Paseo `codex/*` and `claude/*` models) for single-seat roles, adversarial review (`interrogate reviewers`), and Arena (`arena runners`, `arena cross-judge pool`).
- **Effort ceiling.** No role runs above `xhigh` (never write or request `max` or `ultra`).
- **Temporary pause / exclusion filter (`disabled:`).** An active (uncommented) `disabled: <token>[, <token>...]` line in `~/.gemini/config/rules/pstack-models.md` is a **hard block** enforced across every role, panel (`arena runners`, `interrogate reviewers`), `arena cross-judge pool`, `auto` discovery, hardcoded upstream skill defaults/fallbacks (such as `claude-fable-5-2-high` / `claude-opus-5-5-*` in `poteto-mode`, `arena`, `eval`, or `pstack-swarm`), and any delegated review/subagent launched while this rule is active. Commenting it out (`# disabled: ...`) restores all per-role lines without re-editing them.
  - **Token matching (case-insensitive):**
    - Bare provider ID (no `/`, e.g. `claude`, `codex`, `antigravity`, `opencode`): blocks any `<provider>/*` Paseo target with that provider, plus plain non-Paseo `swarm` slugs in that provider's family (`claude` blocks `claude-*`; `codex` blocks `gpt-*`; `antigravity` blocks `gemini-*`). It does **not** block a different provider's third-party quota pool (for example, `disabled: claude` blocks direct `claude/*` without blocking an explicit `antigravity/claude-opus-5-5@high` seat).
    - Provider/model or prefix pattern (contains `/`, e.g. `claude/claude-fable-5-2`, `claude/claude-fable-*`, `antigravity/claude-*`): blocks targets matching that `<provider>/<model>` (ignoring `@<effort>`) or prefix before `*`.
    - Vendor token (`vendor:anthropic`, `vendor:openai`, `vendor:google`, `vendor:xai`): blocks that vendor across every provider and built-in `swarm`.
  - **Runtime handling of disabled entries:** Never spawn a disabled target.
    - In **panel roles** (`interrogate reviewers`, `arena runners`): drop disabled seats, run with the remaining non-disabled seats, and report `disabled-skip: <target>` (never re-add a disabled provider to pad seat count).
    - In **pool roles** (`arena cross-judge pool`): skip disabled entries and pick the first remaining non-disabled entry from a vendor different from the parent session (if none remain, note `single-vendor fallback` or `cross-judge skipped due to disabled`).
    - In **single-seat roles**: fall back to the first non-disabled configured coding/planning target or `inherit-parent`, and report `disabled-fallback: <configured> -> <actual>`.
- **High-cost exception models (`claude-fable-*`).** Keep `claude-fable-*` opt-in: never auto-select it for `auto`, fallback seats, or default `interrogate reviewers` proposals unless explicitly listed (and not blocked by `disabled:`).
- **Vendor families for cross-judging.** Identify vendor family by model/provider: `codex/*` and `gpt-*` are OpenAI; `claude/*`, `*/claude-*`, and `claude-*` (including `claude-fable-*`) are Anthropic/Claude; `antigravity/gemini-*` and `gemini-*` are Google/Gemini; `grok-*` is xAI; any other target uses its model prefix or `<provider>`.
- **Cross-judge selection.** For `arena cross-judge pool`, skip any `disabled:` or exhausted entry and pick the first remaining entry from a vendor family different from the parent session's model (`inherit-parent` and `auto` never act as a cross-vendor judge). If the value is `auto`: in a Paseo MCP session, inspect `list_profiles` (including `usage` reports) / `list_providers` / `list_models` and pick a healthy, non-disabled, non-`claude-fable-*` flagship model (at or below `xhigh`) from another vendor; otherwise query `swarm{action:"models", all:true}` and pick the highest-effort non-disabled detected slug from another vendor (at or below `xhigh`). If only one vendor family is available across active non-disabled backends, fall back to a fresh worker on the session model and note `single-vendor fallback` in the report.
- **Invalid, unentitled, or backend-mismatched targets.** Never invent a model ID or slug.
  - When Paseo MCP is available and an entry is `<provider>/<model>[@<effort>]`, verify it against `list_providers` / `list_models(provider)` (or `list_profiles`). If unavailable, fall back to the closest verified non-disabled model in the same vendor family, or inherit the parent model, and state the fallback.
  - When Paseo MCP is available and an entry is a plain Antigravity slug (no `/`), strip any trailing `-xhigh` / `-high` / `-medium` / `-low` effort suffix and resolve it to a matching non-disabled `antigravity/<model>` (or matching non-disabled Paseo provider/profile such as `claude/<model>`) with `settings.thinkingOptionId` set to that effort.
  - When Paseo MCP is **not** available and an entry is `<provider>/<model>[@<effort>]`, map it to an equivalent non-disabled entitled `swarm` slug if present in `swarm{action:"models", all:true}` (for example, `antigravity/gemini-4-neon@xhigh` -> `gemini-4-neon-xhigh`). If no equivalent exists in `swarm` (for example, `codex/gpt-*` on an account without Antigravity GPT slugs), fall back to another non-disabled detected vendor family (for panels) or omit `model` (`inherit-parent`), and state `non-Paseo fallback: <configured> -> <actual>`.
  - If built-in `swarm` rejects a configured slug, fall back to the closest non-disabled detected slug in the same family from `swarm{action:"models", all:true}`, or omit `model` (`inherit-parent`), and state the fallback.

## Running workers in Antigravity

### Paseo-managed sessions (preferred when Paseo MCP is available)

When Paseo MCP tools (`create_workspace`, `create_agent`, `send_agent_prompt`, `list_profiles`, etc.) are available in the current session, prefer launching child agents through Paseo MCP over Antigravity's built-in `swarm` or `invoke_subagent`. That keeps worker progress, transcripts, and cancellation directly accessible in the Paseo UI and unlocks cross-provider seats (`codex`, `claude`, `antigravity`, `opencode`, etc.).

- **Workspace isolation:** For code-writing or parallel workers, create a worktree workspace first with `create_workspace` (`isolation: "worktree"`) and pass its `workspaceId` to `create_agent`. For read-only reviewers or verifiers that share the current checkout, omit `workspaceId` on the calling daemon (or pass the target `workspaceId`) and explicitly instruct them not to edit files.
- **Resolving `<provider>/<model>[@<effort>]` with Paseo profiles, usage, and capabilities:**
  1. Call `list_profiles` first to check configured launch bundles and any host `usage` reports referenced by each profile's `usageReportIds`.
  2. Enforce `disabled:` before launching anything. Also inspect non-stale `usage` windows for the target profile/provider: if a quota window is exhausted (`remainingPct == 0` with extra usage disabled/unavailable) and the user did not explicitly force that provider for this turn, treat it like a disabled seat (skip in panels or fall back to a healthy non-disabled target and report `usage-fallback: <configured> -> <actual>`). When a window is nearly exhausted (e.g., `remainingPct <= 10%`), avoid picking it for `auto` or fallback seats and note the tight remaining quota to the operator.
  3. When a profile matches the target's `provider` and `model` (if multiple match, prefer the one matching `@<effort>` or whose `notes` fit the role), copy its `modeId`, `systemPrompt`, and `options` (`settings.features`) into `create_agent`.
  4. Set `provider: "<provider>/<model>"` and `settings.thinkingOptionId` to the role entry's `@<effort>` (capped at `xhigh`, overriding the profile's default `thinkingOptionId` when `@<effort>` is explicitly configured, or keeping the profile's value when omitted).
  5. Always verify `settings.modeId` and any `settings.features` keys/values via `inspect_provider` before calling `create_agent` — never guess `modeId` or hardcode unsupported feature keys (such as `fast_mode: true`). If no profile matches, discover valid targets with `list_providers`, `list_models`, and `inspect_provider`.
- **Kickoff prompt (`initialPrompt`) across providers:** Put `Read <pstack>/skills/poteto-mode/worker.md before anything else.` (with `<pstack>` resolved to an absolute path) at the top of `initialPrompt`, plus `<pstack>/skills/poteto-mode/SKILL.md` for playbook work. Include `<pstack>/docs/harness/antigravity.md` for `antigravity` children; for non-Antigravity Paseo children (`codex`, `claude`, `opencode`, etc.), omit Antigravity-only tool mappings and instruct them to use their own native tools (inlining any essential constraints if the child's sandbox restricts reading files outside the workspace).
- **Waiting and lifecycle:** `create_agent` defaults `notifyOnFinish` to `true`; stop calling tools and wait for the completion notification instead of polling. Use `send_agent_prompt` for follow-ups, and land or capture a child's changes before calling `archive_agent`, `kill_agent`, or `archive_workspace`.
- **Remote-host permission constraint (`serverId`):** `list_pending_permissions` and `respond_to_permission` operate only on the calling daemon, so a parent agent cannot approve permission prompts raised by a child running on a remote `serverId`. For routine work on a remote host that touches paths or tools outside the workspace, confirm the scope with the operator up front and launch the child with an appropriate `settings.modeId` (verified via `inspect_provider`) so it does not stall on an unapprovable prompt.
- **Fallback:** When Paseo MCP is not available in the session — or for Antigravity-only helper types such as `browser` or `image-generator` that have no Paseo equivalent — fall back to Antigravity's built-in `swarm` and `invoke_subagent` below.

### Built-in `swarm` (non-Paseo fallback for model-pinned workers, isolated workspaces, and panels)

When Paseo MCP is unavailable, use Antigravity's built-in `swarm` tool whenever a role needs a specific model slug, parallel fan-out (`/pstack-swarm`, `/arena`, `/interrogate`), or an isolated workspace. Built-in `swarm` workers do not automatically load `agents/poteto-agent.md`, so include the plugin's `poteto-mode` file paths in the first line of the brief:

```text
swarm{action:"title", title:"<task title>"}
swarm{action:"add", name:"<worker-name>", model:"<slug-or-omit-for-inherit-parent>", workspace:"share"|"branch"|"inherit", brief:"Read <pstack>/skills/poteto-mode/worker.md, <pstack>/skills/poteto-mode/SKILL.md, and <pstack>/docs/harness/antigravity.md in full before any other work, and read <pstack>/skills/principle-<name>/SKILL.md whenever you apply a principle.\n<goal and task>"}
```

- Use `workspace:"share"` for code-writing workers that need an isolated working copy sharing the repository, or `workspace:"branch"` for full clone isolation (such as competing `arena` or `interrogate` candidates).
- Use `workspace:"inherit"` for read-only reviewers and verifiers, explicitly instruct them not to create or edit files, and check `git status` afterward.
- Coordinate live workers with `post_message`, `read_board`, and `swarm_wait`. Land a worker's changes before calling `swarm{action:"kill", name:"<worker-name>"}`, because `kill` removes its workspace.

### Helper subagents (`invoke_subagent`)

| Purpose | Call |
| --- | --- |
| Playbook delegate following `poteto-mode` | `invoke_subagent(TypeName: "poteto-agent", Role: "<2-5 word role>", Prompt: "Read <pstack>/skills/poteto-mode/worker.md and <pstack>/docs/harness/antigravity.md before anything else.\n...", Workspace: "inherit"\|"share"\|"branch")` |
| Comment removal (`/no-comments`) | `invoke_subagent(TypeName: "comment-sicko", ...)` |
| Lightweight read-only research | `invoke_subagent(TypeName: "research", ...)` |
| Browser verification (`/visual-parity`, UI proof) | `invoke_subagent(TypeName: "browser", Model: "flash", ...)` |
| Diagram or image generation (`/teach`) | `invoke_subagent(TypeName: "image-generator", ...)` |

After calling `invoke_subagent`, stop calling tools and wait for the completion notification. Continue an active subagent with `send_message`, or stop one with `manage_subagents(Action: "kill", ConversationIds: [...])`.
