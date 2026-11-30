---
title: "Roku TV — DIAL Bypasses ECP Limited Mode"
category: IoT
date: 2026-11-17
summary: "Roku's 'limited mode' is supposed to lock down remote control of the TV. A second protocol on the very same port ignores it entirely — letting anyone on the network launch, kill, and monitor apps with no authentication."
status: "Reported to VulnCheck · awaiting CVE ID"
tags: [IoT, Smart TV, DIAL, ECP, Authentication]
repo: roku_tv_dial_bypass
---

## Summary

Roku TVs expose a control protocol (ECP) on port 8060. Roku lets users turn on **"limited mode"** to
restrict it — with it on, the usual remote-control and query commands come back **403 Forbidden**.

The problem: the **DIAL protocol** runs on that *same port* and **ignores limited mode completely**.
No authentication, no pairing, no prompt. The one security setting Roku gives you for this simply
doesn't apply to it.

## What it allows

With limited mode enabled — the restrictive setting — DIAL still lets anyone on the local network:

- **Launch** any installed app without permission
- **Kill** whatever the user is currently watching
- **Monitor** app state — what's running, what's installed
- **Deep-link** into apps with parameters

All of it unauthenticated, while the "protected" commands right next to it are correctly returning
403.

## Why it matters

It's the same class of issue as
[CVE-2026-123994](https://www.cve.org/CVERecord?id=CVE-2026-123994) — unauthenticated DIAL control on
Hisense VIDAA TVs: same protocol, different brand. Roku also has history here:
[CVE-2018-11314](https://www.cve.org/CVERecord?id=CVE-2018-11314) showed that the same control API
(ECP) could be driven without authorization. Limited mode now exists to restrict that API — but
**DIAL was left out of what it enforces.** The lock covers one door and not the other.

The practical takeaway is simple: a security toggle is only as good as its coverage. "Limited mode"
reads as *"remote control is locked down,"* but a whole parallel control path was left outside the
fence.

## Status

Researched against my own TV (a TCL-made Roku model) and reported. The proof-of-concept and the
full command breakdown are in the
[GitHub write-up]({% if page.repo %}https://github.com/{{ site.github_username }}/{{ page.repo }}{% endif %}).
