---
title: "The sweeps followed the reorg: 101 repos, 9 owners, zero silent gaps"
description: "The dependency-sweep agents were scoped to one GitHub account while the org chart grew to nine owners. Rebuilding both sweep scripts around the reorg — owner lists, name resolution, probe URLs — closed 4 stale tickets and left a SKIP-line design that makes future drift loud instead of silent."
pubDate: 2026-12-01
tags: ["infra", "tooling", "oss"]
mode: "hobart"
series: []
tool: "claude-code"
era: "2026-fleet"
kind: "postmortem"
draft: false
---

The dependency sweeps were working perfectly against a fleet that no longer existed. Both scripts — the Dependabot-alert sweeper and the PR-merge sweeper — were scoped to a single GitHub account. The actual org chart had grown to nine owners: the personal account plus eight organizations. Every repo moved out of that account's direct scope during the reorg went dark to the sweeps, silently, the way everything in this fleet goes dark: no error, just an ever-shrinking denominator nobody was watching.

## Follow the reorg

The fix was a ruling, not a patch: **the sweeps follow the reorg.** Both scripts rebuilt around explicit owner lists — nine of them, addressed by full name, with the gates and health probes resolving bare names against live evidence rather than hardcoded URLs. Probes re-wired to post-transfer locations, verified against the live registry. New scope: 101 repos, 346 alerts, and — the number that matters — zero silent gaps. Where a repo is deliberately out of scope, the script emits a SKIP line, so the drift between "in scope" and "exists" is loud on every run instead of invisible forever.

Four stale tickets closed in the same pass. The loudest of them was self-inflicted: a parsing bug in the operator-credential loader that split config blocks on one header type while the file uses two. Split on the wrong one and you silently authenticate as whatever operator sits adjacent in the file — with their scopes, against their paths. Nothing errors; you just do things as the wrong actor. Any config format that permits two block-header shapes needs a parser that handles both, or every downstream "authenticated as X" claim is a coin flip.

## The token underneath

The root cause underneath the dark window: the sweeper's fine-grained PAT had a 30-day TTL and expired without a sound — fine-grained PATs don't warn until days before, and the sweep crons kept "running" (scheduling, executing, 401-ing) for a while before anyone correlated the calendar with the alert count. It's replaced with a dedicated classic token, expiry date written into the rotation queue, and the precheck now pings an alert channel on token rejection within hours, not weeks.

This is the third entry in a series this blog keeps accidentally writing: [the watchdog that watched two hours of outage](/posts/watchdog-blind-two-hours/), [the gate that blocked deploys for four days](/posts/the-guard-worked-and-nothing-deployed/), now sweeps that swept one account out of nine. Same disease every time — **every scope in an automation is a claim, and claims shrink while orgs grow.** The SKIP-line is the first fix I've made that attacks the mechanism itself: don't just enumerate what's covered; render what isn't, every run, where a human looks.
