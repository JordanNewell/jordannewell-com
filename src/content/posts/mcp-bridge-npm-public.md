---
title: "Dots, group kills, and an npm package that went public"
description: "A primitive for supervising spawned agents — store, supervisor, heartbeat monitor, CLI — shipped through a six-wave build, then the underlying bridge hit npm as 1.0.3 under an MIT license. Five lessons from CI that doesn't run, JSON state that lies, and kills that need process groups."
pubDate: 2026-12-01
tags: ["ai", "agents", "oss"]
mode: "hobart"
series: []
tool: "claude-code"
era: "2026-fleet"
kind: "win"
draft: false
---

The agent-gateway repo got its biggest single push of the year this week: a "dots" primitive — spawn a named agent, supervise it, watch its heartbeat, kill it cleanly — built across six waves of subagent implementation with spec review between each, then merged with 74 tests. The part that matters more: the underlying MCP bridge is now on npm as `@leverframe/mcp-bridge` 1.0.3, MIT-licensed, installable with npx. Point of no return, passed on purpose.

## What dots are

A dot is the smallest unit of "a persistent agent exists and is accounted for": a registry entry, a supervisor that owns the process, a heartbeat monitor that notices when the process stops being alive, and CLI verbs for all of it. The design spec went through four independent fan-out reviews before any code existed — and the reviews caught three critical-class bugs that were *in the plans themselves*. Verbatim plan code is not verified code. That's now a standing assumption.

## The kill that needs a process group

The one lesson with teeth: **spawning through a shell means your kill signal lands on the shell, not the server.** `/bin/sh -c` doesn't exec-optimize `node -e`, so the "process" the supervisor tracked was a wrapper. Signaling it left the real Node server holding the port, orphaned and detached. The fix is `detached: true` plus a negative-PID kill — `process.kill(-pid)` — which reaches the whole process group. Anything that supervises spawned processes and kills by single PID through a shell has this bug sleeping in it.

## Four smaller ones, kept for the record

| Finding | Consequence |
|---|---|
| GitHub runs no CI while a PR is conflicted | "No checks running" was the bug, not a symptom |
| Per-file Linux runs ≠ CI | CI runs all test files in parallel; the full-suite gate is the only gate |
| `node:test` options go *before* the callback | Trailing options are silently ignored — skip markers that never skip |
| Runtime fields leaked into persisted JSON state | A stale `_killing: true` on disk permanently silenced the restart path |

That last one is my favorite, because it's the state-file version of [the watchdog that watched the outage happen](/posts/watchdog-blind-two-hours/): the persisted state claimed a kill was in progress, nothing was in progress, and the recovery logic believed the file over reality. `save()` now strips underscore-prefixed keys; the deeper rule is that derived runtime state should never be authoritative on disk.

## Public means the clock starts

MIT flip, bin shim, npx-first README, tag, release. Done. The point of no return for an npm package is the first publish — after that, the name is taken, the version history is public, and the project owes the registry a maintained artifact. The bridge earned it: it's been running fleet infrastructure for months under a private license, and the release was extraction, not exposure. What ships next is adapters, but the primitive is out.
