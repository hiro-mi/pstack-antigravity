---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget. Detects your available Paseo MCP providers/profiles (when available) and Antigravity models, and writes your user drop-in override file at ~/.gemini/config/rules/pstack-models.md. Use for /setup-pstack, "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

Write `~/.gemini/config/rules/pstack-models.md`, a user-owned drop-in override rule outside the plugin directory that overrides the plugin's default role lines in `rules/pstack-models.md`. Keeping user choices in `~/.gemini/config/rules/` (outside `~/.gemini/config/plugins/pstack/`) keeps them readable under Antigravity's protection boundary and prevents plugin reinstalls or `git pull` updates from overwriting your configuration.

## Steps

### 1. Detect available models

Detect models from the active execution backend(s):

1. **Paseo MCP (preferred when available in the session):**
   - Call `list_profiles` first to inspect the user's configured launch profiles (`name`, `provider`, `model`, `thinkingOptionId`, `modeId`, `notes`) **and any host `usage` reports** referenced by `usageReportIds` (note tight or exhausted windows such as `remainingPct <= 15%`, `resetsAt`, and whether `extra_usage` is disabled).
   - Call `list_providers` to find every provider with `status: "available"` (for example `codex`, `claude`, `antigravity`, `opencode`).
   - Call `list_models` for each relevant available provider (at minimum `codex`, `claude`, `antigravity`, plus any provider referenced by `list_profiles` or requested by the user) to verify exact model IDs and supported `thinkingOptions` (capped at `xhigh`; ignore `max` and `ultra`).
   - Represent Paseo model choices in `<provider>/<model>@<effort>` format (or `<provider>/<model>` if the model exposes no `thinkingOptions`), for example `codex/gpt-6.3-astra@xhigh`, `claude/claude-opus-5-5@xhigh`, or `antigravity/gemini-4-neon@xhigh`. At launch time, matching profiles from `list_profiles` supply `modeId`, `systemPrompt`, and verified `features` automatically.
2. **Antigravity built-in models (primary when Paseo MCP is unavailable, or optional cross-check for non-Paseo fallback):**
   - When Paseo MCP is unavailable, call `swarm{action:"models", all:true}` to enumerate every model slug built-in `swarm` workers accept in this session, and optionally run `agy models` via `run_command` to cross-check entitled models.
   - When Paseo MCP is available, you may optionally run `agy models` to note which models also work outside Paseo without needing to call `swarm`.
3. **If neither source returns models:** Ask the user to paste the model targets or slugs available in their environment.

Never write a real target or slug you have not confirmed is available in step 1. The aliases `inherit-parent` and `auto` are always valid even though they are not listed as models.

### 2. Load current state and propose defaults

Check whether `~/.gemini/config/rules/pstack-models.md` already exists.

- **If it exists:** Read its `# budget` line, any active `disabled:` line, and all role lines as the current choices. Drop retired role names not listed in step 5 (such as `hardest tasks`, `architect runners`, `reflect tooling`, or `why investigators`), and migrate any `swarm workers` line to `pstack-swarm workers`. Keep `interrogate reviewers`, `arena runners`, and `arena cross-judge pool` independent — never overwrite one with another on re-runs. Note any dropped/migrated lines, tight/exhausted quotas from `list_profiles` `usage`, or newly available Paseo providers/profiles in step 3(d) without silently overwriting existing choices.
- **If it does not exist:** Build initial proposals from the detected models in step 1:
  - Identify the **standard flagship** target (at or below `xhigh`) per vendor family in the detected set. **Keep `claude-fable-*` opt-in**: do not auto-propose `claude-fable-*` as the default Anthropic seat — propose the standard Anthropic flagship (such as `claude/claude-opus-5-5@xhigh` in Paseo or `claude-opus-5-5-high` in `swarm`) unless the user explicitly chooses Fable.
    - In a Paseo MCP session, prefer `<provider>/<model>@<effort>` targets backed by configured `list_profiles` or verified standard flagships per available vendor family (for example OpenAI `codex/gpt-6.3-astra@xhigh` or latest `gpt-*-astra`, Anthropic `claude/claude-opus-5-5@xhigh`, and Google Gemini `antigravity/gemini-4-neon@xhigh`).
    - Outside Paseo, use the top detected standard Antigravity `swarm` slug per vendor family (for example Gemini `gemini-4-neon-xhigh`, Claude `claude-opus-5-5-high`, and GPT if present).
  - For single-seat roles (`design and plan (architect, multi-phase-plan)`, `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `pstack-swarm workers`), propose a top detected standard coding/planning target or `inherit-parent`.
  - For `judgment and prose`, propose `inherit-parent`.
  - For **adversarial review** (`interrogate reviewers` — runs frequently on PRs and diffs via `/interrogate`), propose one standard flagship per available vendor family (for example Astra + Opus + Neon, excluding `claude-fable-*` by default; at least 2 entries).
  - For **Arena bakeoff & judge** (`arena runners` and `arena cross-judge pool` — configured separately from `interrogate reviewers`), propose one standard flagship per available vendor family (users may explicitly opt into `claude-fable-*` for Arena without affecting `interrogate reviewers`).

### 3. Budget, pauses, map, and confirm

**(a) Ask for a budget.** Use `ask_question` with these exact options, naming the current budget if `~/.gemini/config/rules/pstack-models.md` already records one (or noting that `large` matches the skill defaults):

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Ask about temporary provider/model pauses (`disabled:`).** Summarize any current `disabled:` line and any tight or exhausted quota windows reported by `list_profiles` `usage` (including reset times and any alternate quota pool such as `antigravity/claude-opus-5-5@high`). Ask via `ask_question` whether to pause any provider or model (for example `claude` or `claude/claude-fable-5-2`) using the `disabled:` line, which hard-blocks matching targets across all roles, panels, `auto`, and fallbacks without deleting the underlying role configuration.

**(c) Apply the budget.** Keep any role the user explicitly customized by vendor/provider/model or alias (`inherit-parent`, `auto`) on re-runs, and keep `interrogate reviewers`, `arena runners`, and `arena cross-judge pool` independent. Move each real target's effort on the ladder `xhigh` > `high` > `medium` > `low`: `large` keeps the top effort (capped at `xhigh`), `medium` lowers one step, and `small` lowers two steps (never write `max` or `ultra`).

- For Paseo `<provider>/<model>@<effort>` targets: shift `@<effort>` using that model's supported `thinkingOptions` from `list_models(provider)` (picking the highest supported option at or below the target effort; omit `@<effort>` if the model has no `thinkingOptions`).
- For plain Antigravity slugs: shift the slug's effort token; if the shifted slug is not in the detected set, pick the highest detected slug in the same family at or below the target effort, or mark the role as needing a choice. Never append `-fast` unless that exact slug appears in the detected set.
- `inherit-parent` and `auto` do not change.

**(d) Show the roles in clear groups and confirm.** Display:
1. Active `disabled:` pause filter (if any) and which configured seats are currently paused by it
2. Single-seat roles (`design and plan`, `judgment and prose`, `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `pstack-swarm workers`)
3. **Adversarial review (`interrogate reviewers` — `/interrogate`)**, clearly separated from Arena so the user can customize review models independently
4. **Arena bakeoff & judge (`arena runners`, `arena cross-judge pool`)**

Note matching Paseo profile names, mark any unavailable entry as needing a choice, and list any dropped/migrated lines or newly available Paseo providers/profiles from step 2. Ask via `ask_question` whether to accept as-is or adjust specific groups/roles (`interrogate reviewers`, `arena` roles, single-seat roles, or `disabled:`), offering the detected Paseo `<provider>/<model>@<effort>` targets (highlighting configured profiles and noting `claude-fable-*` as opt-in), plain Antigravity slugs when relevant, plus `inherit-parent` and `auto`. Note that `interrogate reviewers` and `arena runners` spawn one worker per non-disabled listed entry, while `arena cross-judge pool` picks the first non-disabled entry from a vendor different from the parent session (`inherit-parent` and `auto` never act as a cross-vendor judge, and `claude-opus` and `claude-fable` count as one vendor).

### 4. Validate

Every role entry written must satisfy one of:

- `inherit-parent` or `auto`
- A Paseo `<provider>/<model>[@<effort>]` target whose `<provider>` is `available` in `list_providers`, whose `<model>` appears in `list_models(provider)` (or `list_profiles`), and whose `@<effort>` (if present) is in that model's supported `thinkingOptions` at `xhigh` or below.
- A plain Antigravity slug that appears in the step 1 detected set (`swarm{action:"models", all:true}` / `agy models`) at `xhigh` or below.

For `disabled:` (when active), confirm each token is a valid provider ID, `<provider>/<model>` (or `<provider>/<prefix>*`) pattern, or `vendor:<family>` token, and confirm that at least one usable non-disabled target remains for the user's active workflow.

If any chosen entry is unavailable or invalid, stop and ask again.

### 5. Write the user override file

Write `~/.gemini/config/rules/pstack-models.md` (creating `~/.gemini/config/rules/` if needed) with `trigger: always_on` frontmatter so Antigravity loads it automatically as a user rule. Overwrite the entire file so re-runs are idempotent. Do not modify `<pstack>/rules/pstack-models.md`.

Shape:

```markdown
---
description: User-owned pstack per-role model overrides (Antigravity / Paseo MCP)
trigger: always_on
---
# pstack user model overrides (Antigravity / Paseo MCP)
# Lives in ~/.gemini/config/rules/ (outside ~/.gemini/config/plugins/pstack/) so plugin updates keep your choices.
# Delete a line to fall back to the plugin default in rules/pstack-models.md.
# Entry formats:
#   - Paseo MCP: `<provider>/<model>@<effort>` (e.g. `codex/gpt-6.3-astra@xhigh`, `claude/claude-opus-5-5@xhigh`, `antigravity/gemini-4-neon@xhigh`)
#   - Pure Antigravity swarm slug: `<model-slug>` (e.g. `gemini-4-neon-xhigh`, `claude-opus-5-5-high`)
#   - Alias: `inherit-parent` or `auto` (runs on the parent session model)
# Temporary pause filter (hard-blocks matching providers/models across all roles, panels, auto, and fallbacks):
#   - Uncomment `disabled:` to pause without editing per-role lines (e.g. `disabled: claude`, `disabled: claude/claude-fable-5-2`, `disabled: vendor:anthropic`)
# defaults: 3
# budget: large (xhigh)
# disabled: claude
design and plan (architect, multi-phase-plan): <target-or-inherit-parent>
judgment and prose: inherit-parent
feature, refactoring: <target-or-inherit-parent>
bug-fix: <target-or-inherit-parent>
perf-issue: <target-or-inherit-parent>
hillclimb: <target-or-inherit-parent>
pstack-swarm workers: <target-or-inherit-parent>
interrogate reviewers: <target-1>, <target-2>[, <target-3>]
arena runners: <target-1>, <target-2>[, <target-3>]
arena cross-judge pool: <target-1>, <target-2>[, <target-3>]
```

### 6. Confirm

Tell the user that `~/.gemini/config/rules/pstack-models.md` was written and applies on the next pstack skill invocation or new session. Re-running `/setup-pstack` updates it.

### 7. Offer a verification skill (optional)

Check whether the active project already has a `verify-*` skill or verification harness. If not, offer once: "Want a project-local verification skill so agents can drive the app like a user and prove changes work? I can generate one with `/create-verification-skill`." On yes, read `../create-verification-skill/SKILL.md` relative to this skill and follow it. On no, move on.

### 8. Offer a formal verification skill (optional)

Check whether the active project already has a formal verification skill. If not, offer once: "Want a formal verification skill so agents can prove a key property holds across all cases in scope? I can generate one with `/create-formal-verification-skill`." On yes, read `../create-formal-verification-skill/SKILL.md` relative to this skill and follow it. On no, move on.
