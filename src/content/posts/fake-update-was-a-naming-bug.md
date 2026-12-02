---
title: "The fake Moshi update was real installs and a wrong filename"
description: "An app that kept prompting for the same update for weeks had actually installed it every time — the updater staged the new binary under the old name while the shortcut kept launching the old one. Root cause in one on-disk version check, then the supervision scaffolding around it got torn down on purpose."
pubDate: 2026-12-02
tags: ["ai", "infra", "debugging"]
mode: "hobart"
series: []
tool: "claude-code"
era: "2026-fleet"
kind: "debug-story"
draft: false
---

For weeks, Moshi — the desktop app I run my agent sessions through — kept offering the same update. Accept it, watch it install, relaunch — and the prompt came back, next session, same version number. Third time through this loop I stopped trusting the update prompt and checked the disk instead. The disk settled it in one look.

## The installs were real

The updater had been working the whole time. Every "install" staged the new binary on disk, correct version and everything. But it staged it as `Moshi.exe`, while the shortcut and the launched process ran a binary named `Moshi Go.exe` — which stayed on the old version forever. Somewhere upstream, the app was renamed and the updater never followed. The version check compared the *launched* binary, the installer wrote a *different* file, and the loop closed: update available → install succeeds → wrong binary still launched → update available.

So the "fake update" was real installs plus a naming bug. The version prompt wasn't lying about the install; it was telling the truth about a file nobody ran. The fix was unglamorous: verify the staged binary's version and LastWriteTime against the launched one, swap it manually, keep `.bak` copies of both.

The lesson is the same shape as [the doctor exit code](/posts/openclaw-doctor-exit-code/): the claim on screen and the artifact on disk are two different witnesses, and only one of them is under oath. Here it was worse — there were *three* artifacts (staged file, launched file, shortcut target) and the UI compared the wrong pair.

## Then the scaffolding came down

Getting the binary fixed surfaced something else: the telemetry plumbing built around this app was mostly dead weight. A scheduled task on the workstation was forwarding heartbeat pings to ntfy — and had been actively relaying supervisor age-gate pings until it was killed. A systemd unit on the fleet server was enabled but dead. Editor hooks wired into every Claude Code session fired a session-end event exactly once, in October, and never again.

None of it was doing its job, and all of it was doing *something* — forwarding pings, spawning processes on session start, holding config keys. The teardown verdict: kill the task, the unit, the daemon, and the hooks; keep exactly one piece (the local serve process on the workstation, which is the one part that demonstrably worked).

The net effect on signal routing: infrastructure alerts now go to the ntfy app and the Discord alerts channel. They no longer route through the app that couldn't update itself. That's not a loss — that was never a path anyone read.

## The rule

**When an update "fails" repeatedly, version-compare the file that actually launches, not the file the installer says it wrote.** An updater can succeed at every step of its own contract and still update nothing, if any step in the middle renames a file. And once you've caught a supervision pipeline that reports health while doing nothing, tear it out rather than repair it — the honest topology (two channels that get read) beats the aspirational one (five channels nobody watches).
