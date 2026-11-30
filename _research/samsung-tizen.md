---
title: "Samsung Tizen TV — Inconsistent Authentication"
category: IoT
date: 2026-11-18
summary: "A Samsung smart TV gates remote control behind a pairing prompt, but leaves surveillance, device fingerprinting, geolocation, and app disruption completely unauthenticated on other ports — some of it even with the TV's own security setting turned on."
status: "Reported to VulnCheck · awaiting CVE ID"
tags: [IoT, Smart TV, UPnP, DIAL, Authentication]
repo: samsung_tv_auth_bypass
---

## Summary

Samsung Tizen smart TVs have an authentication model that only half exists. Controlling the TV
through its main remote-control port requires a pairing handshake — the TV pops up a *"Allow this
device to connect?"* prompt that someone has to physically accept. But several **other** services on
the same TV expose surveillance, device fingerprinting, geolocation, and app control with **no
authentication at all** — and the TV's own "device authentication" setting is **off by default** and
incomplete even when switched on.

In other words: Samsung clearly decided unauthenticated control was a risk — they built a consent
prompt to stop it — and then left overlapping ways to do the same things wide open.

## What's exposed

Working from a TV on my own bench, I mapped what each service would answer without any pairing or
token:

- **Surveillance.** A UPnP service answers read commands with no auth: current volume and mute
  state, *what media is playing*, and the exact playback position and duration. In the default
  configuration it also accepts **writes** — changing volume, muting, and pushing arbitrary media to
  the screen.
- **Device fingerprinting.** Multiple services hand out serial numbers, MAC addresses, UUIDs, model
  and firmware details, OS version, region, and developer-mode state — **even with device
  authentication turned on.**
- **Geolocation.** One service leaks the **router's BSSID**, which maps to a physical street
  location through public WiFi-geolocation databases.
- **App disruption.** The DIAL protocol will **force-close running apps** (Netflix, YouTube, and
  Amazon confirmed) with no auth — *even with device authentication on.* Samsung blocks app
  *launch* but leaves app *kill* open.
- **Remote wake.** The TV's MAC address leaks in its discovery responses, so it can be woken from
  standby with Wake-on-LAN and then queried — the user is never prompted.

## Why this isn't "by design"

The strongest evidence that this is a gap and not an intended feature is Samsung's own behavior:

1. **They built an authentication gate.** The pairing prompt on the main control port exists
   specifically so the user decides who controls the TV.
2. **The capabilities overlap.** Both the gated path and the open UPnP path control the same
   things — volume, mute, playback. Samsung locked one door and left the other open.
3. **The open path does *more*.** UPnP can read what's currently playing and push media — things the
   "secured" path can't even do.
4. **Their own firmware advertises token authentication** as a supported feature. The unprotected
   services simply ignore it.

A vendor can't claim "it's by design" when they put a consent prompt on one port and left
overlapping functionality unprotected on another. The prompt is their own admission that
unauthenticated access is a problem.

## Status

This was researched against my own device and has been written up and reported. Full technical
detail — ports, commands, and the default-vs-enabled breakdown — is in the
[GitHub write-up]({% if page.repo %}https://github.com/{{ site.github_username }}/{{ page.repo }}{% endif %}).
