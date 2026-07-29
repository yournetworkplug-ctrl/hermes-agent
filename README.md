# Telegram adapter: per-profile allowlist reads under `multiplex_profiles`

Fixes the Telegram mirror of [NousResearch/hermes-agent#72348](https://github.com/NousResearch/hermes-agent/issues/72348) — the Telegram adapter's pre-filter reads `os.getenv("TELEGRAM_ALLOWED_USERS")` which sees the **default** profile's container env, not the served profile's `.env`. Under `multiplex_profiles: true`, a multiplexed Telegram bot silently rejects messages from its own legitimate users.

`adapter.py.patch` in this PR applies the fix. After review, run:

```bash
git apply adapter.py.patch
```

## Root cause

In v0.19.0, `gateway.run` installs the served profile's secret scope around `_handle_message` via `_profile_runtime_scope`, so the runner's `_is_user_authorized` callback reads the right `TELEGRAM_ALLOWED_USERS`. But the Telegram adapter has its OWN pre-filter at three call sites that runs **before** the runner sees the event:

| Site (v0.19.0) | Reads | Purpose |
|---|---|---|
| `plugins/platforms/telegram/adapter.py:942` | `os.getenv("TELEGRAM_ALLOWED_USERS", "")` | Inline-button callback auth fallback |
| `plugins/platforms/telegram/adapter.py:1012` | `os.getenv(...)` for 6 keys | `_telegram_auth_env_configured()` early-exit |
| `plugins/platforms/telegram/adapter.py:1091` | `os.getenv(...)` | Inline-auth fallback |

These run inside the python-telegram-bot library's update callback, BEFORE the event reaches `_handle_message` and the runner's scope is installed. So `os.getenv` returns the default-profile allowlist, and the served profile's own user is rejected against the wrong list.

## Fix

Replace the raw `os.getenv` reads with `gateway.authz_mixin._auth_env` — the same scope-aware reader that PRs #61985/#65629/#65700 introduced for the gateway authz layer. `_auth_env` checks `current_secret_scope()` first (reads from the served profile's `.env` when a scope is installed) and falls back to `os.getenv` only when no scope is present.

This sidesteps the `seeded_extra`-before-init issue that `GottZ` flagged in PR #72427's review: we don't mutate `os.environ`, we don't seed into `PlatformConfig.extra`, we just prefer the scope-aware read on every check.

## Verified end-to-end on v0.19.0

Two Telegram profiles under `multiplex_profiles: true`:
- Default profile: `TELEGRAM_ALLOWED_USERS=179552339` (container env)
- Stackwire profile: `TELEGRAM_ALLOWED_USERS=343175548` (`profiles/stackwire/.env`)

Before patch: client `343175548` blocked 8+ times across 04:26–08:05 UTC, logged as:
```
[Telegram] Blocked unauthorized user 343175548 in chat 343175548
```

After patch: client sent 5 messages successfully today (text + photo), zero re-occurrences.

## Scope notes

- **Telegram only.** Discord has the parallel bug covered by issue #72348 and the partial PR #72427. This PR does NOT touch Discord.
- **Allow-all flags NOT touched.** `TELEGRAM_ALLOW_ALL_USERS` / `GATEWAY_ALLOW_ALL_USERS` are read the same way as `TELEGRAM_ALLOWED_USERS` and have the same gap — out of scope for this Telegram-only fix but worth a follow-up per `jackjin1997`'s scope note on #72348.
- **`_apply_yaml_config` first-writer-wins env-bridging NOT touched.** Same pattern as Discord; consolidation belongs in a separate PR.

## Why a patch file instead of an applied commit?

The Telegram adapter file is 9984 lines / 471 KB — too large for clean in-PR review of a single hunk. Shipping the patch as a `.patch` file lets reviewers apply it locally with `git apply` and inspect the diff in their preferred viewer before any merge. If maintainers prefer an applied commit, happy to re-do this PR with the patch applied and the diff inline.

## Files in this PR
- `adapter.py.patch` — the patch (apply with `git apply`)
- `README.md` — this file
