---
title: "humannewell.org is live: a nonprofit promise made honestly, before incorporation"
description: "A new public surface — careers-first, donations pending, no incorporation yet. The founding posture is a verbatim honesty line on the careers page, a Discord bot endpoint with zero running processes, and a deploy pipeline that was red because a secret never existed."
pubDate: 2026-11-28
updatedDate: 2026-12-01
tags: ["projects", "ai", "oss"]
mode: "hobart"
series: []
tool: "claude-code"
era: "2026-fleet"
kind: "decision"
draft: false
---

New public surface this week: **humannewell.org** — the org site for the nonprofit side of the fleet work. It's live end to end: Cloudflare Pages, a D1 database with migrations applied remotely, a double-opt-in newsletter that sends real email through the mail server, and a careers page. This post is the design record for the decisions that shaped it, because two of them are unusual.

## The careers page leads with the uncomfortable sentence

The org is not incorporated yet. Nobody gets paid. Rather than dress that up, the careers page opens with it, verbatim: "Nobody here gets paid yet." This is a Founding Council, not a board, because a board implies an entity that doesn't exist. The pitch to early contributors is honesty-first: help build the thing, shape what it becomes, get named for it. Recruiting on transparency instead of compensation is a bet that the right people for a not-yet-funded nonprofit are exactly the people who don't need the fiction of one.

The nonprofit-form ruling, made deliberately: informal and personal now, with the destination being an own 501(c)(3) later. Option B (fiscal sponsorship) examined and not planned.

## A Discord bot with zero processes

The Discord integration shipped as an HTTP endpoint, not a bot process: slash commands verified with Ed25519 signature checks, served statically from the edge. No gateway connection, no reconnect loop, no watchdog needed — there's nothing to watchdog. PING validated end to end on day one. For an org whose whole thesis is honest accounting of what's running, "the bot is a stateless endpoint" is the honest architecture.

## The pipeline was red because a secret was absent, not wrong

Deploys failed three times before the first green one. Root cause: the API token secret the deploy workflow read **had never been set** — the account ID existed, the token did not, and the error surfaced as generic auth failure rather than "this key is empty." Verified the token's permission scope with a preview deploy first, then set it. Main's been green since.

The Turnstile gate went armed in the same pass — form POSTs without a valid token get a 400 from the API, verified live. One thing on the open list: donations. Stripe keys are the last piece between the site and actually accepting money, and that waits on provider setup, deliberately, since money flows change what the org owes people.

## State of it

Live: site, newsletter (real double-opt-in email), careers, Discord endpoint, Turnstile, green deploys. Pending: Stripe, branch protection flip, and the incorporation clock itself. The site makes a promise — honest, unpaid, building — and the next few months are about keeping it, which starts with the boring infrastructure of actually becoming a thing that can receive money and be named on a form.
