# Copilot Auto OpenCode

## Current Target

- The first milestone is an experimental Auto model mode for GitHub Copilot in OpenCode.
- Treat this repo as a plugin-first proof of concept, not a core OpenCode change by default.
- Do not implement broad cross-provider auto routing in this repo unless the user explicitly expands scope.

## Scope

- This project must ship as an OpenCode plugin.
- Do not turn this into a standalone app, generic SDK, VS Code extension, or unrelated CLI unless the user explicitly asks for that.
- Prefer decisions that keep the plugin boundary clear: plugin entrypoint, plugin-facing configuration, and plugin-compatible packaging.
- Keep explicit non-Auto model behavior intact.
- Gate Auto behavior behind an explicit feature flag that defaults off.

## Commands

- Use Bun-based tooling for local work.
- Prefer `bunx` for build, codegen, lint, formatting, and one-off tool execution.
- If repo scripts are added, prefer `bun run <script>` for those scripts and `bunx` for direct tool execution.
- Do not introduce `npm`, `npx`, `pnpm`, or `yarn` commands unless the user explicitly asks for them.
- If package scripts are added later, keep them Bun-compatible.

## Implementation Rules

- Keep the implementation centered on the OpenCode plugin contract.
- Prefer minimal dependencies and small surface area.
- Avoid scaffolding for multiple runtimes unless there is a concrete requirement.
- Keep configuration explicit and easy to run locally.
- Auto selection must resolve to a concrete model before the LLM request is sent.
- On routing failure, timeout, or unavailable target, use a deterministic fallback model instead of failing the chat.
- Add observability for selected model, reason, fallback usage, and routing latency.
- Treat GitHub Copilot internal endpoints as unstable dependencies and design for breakage.

## Architecture Direction

- Treat the plugin as the product.
- Keep core logic separable from packaging so the plugin entrypoint stays thin.
- Favor a small number of files and simple flow until the real requirements force more structure.
- Prefer a local heuristic resolver first. Keep any remote router path optional and behind an interface.
- Use a synthetic Auto model entry under the GitHub Copilot model set rather than changing non-Copilot providers.
- Rewrite Auto to a concrete model in the plugin path instead of changing every downstream runtime path.

## Research References

- The working discovery references may live under `.tmp/` and are for local research only.
- Do not treat `.tmp/` copies as product code to modify or ship.
- If implementation starts, use the discovery notes to guide the first touchpoints instead of re-initializing the project direction from scratch.

## Validation

- Before claiming work is complete, run the relevant Bun-based verification commands that exist in the repo.
- If no verification commands exist yet, say that clearly and name the commands that should be added.
- The first validation bar is: no regression for non-Auto users, no user-visible hard failure on Auto path failure, and feature-flag-off means zero behavior change.

## Information To Fill In Later

- OpenCode plugin name and identifier
- Target OpenCode version or plugin API version
- Plugin entry file and expected output artifact
- Build command and dev command
- Test strategy
- Release strategy
- Required environment variables or auth setup
- Supported model providers and GitHub Copilot integration scope
- Feature flag key name and runtime disable behavior
- Deterministic fallback model policy
- Resolver inputs, reason codes, and telemetry event shape
