# Copilot Auto OpenCode

Experimental OpenCode plugin work for an Auto model mode backed by GitHub Copilot.

## Current Direction

The first target is a plugin-first proof of concept that lets a user select `Auto` under GitHub Copilot models, then resolves that choice to a concrete model per turn.

This repo is not for a general multi-provider router yet. It is for a GitHub Copilot-only experiment inside the OpenCode plugin boundary.

## Initial Goals

- Keep explicit model selection unchanged for non-Auto users.
- Resolve Auto to a concrete model before the request is sent.
- Fall back to a deterministic default model if routing fails.
- Add enough logging and telemetry to measure decisions, fallbacks, and latency.
- Keep the whole path behind an explicit feature flag that defaults off.

## Current Constraints

- Build and tooling work should use Bun-compatible commands.
- Prefer plugin-level integration before any core changes.
- Treat Copilot internal endpoints as unstable and optional.
- Do not let Auto path failures break the user chat flow.

## Status

This repo is currently in bootstrap and preparation mode. The immediate work is to shape the plugin-facing structure, repo rules, and validation path before implementation starts.
