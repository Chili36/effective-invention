# 2026-12-03: seven green runs that saved nothing

Issue #7.

## Symptom

Every scheduled run from 2026-10-19 to 2026-11-30 was green, but the last commit on `main` was from 2026-10-12.

## Cause

1. Anthropic now applies a limited environment's `allowed_hosts` to `web_search` and `web_fetch`. Ours was empty, so the agent had no web access. It declined to invent prices and committed nothing.
2. The verify step only failed on a list of known push-error phrases. `url_not_allowed` was not among them, so it reported a "legitimate no-change cycle".

## Changes

- The verify step now fails whenever `main` did not move (except for cancelled jobs).
- The task message tells the agent to commit refreshed last-verified dates even when no prices changed.
- Required hosts are listed in `docs/pricing-action.md`. They must be added to the environment in the Claude Console; that setting is not in this repo.
