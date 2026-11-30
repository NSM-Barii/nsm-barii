---
title: "BLE Smart Lock — Unauthenticated Denial of Service"
category: IoT
date: 2025-12-24
summary: "A Bluetooth smart padlock accepts unlimited unauthenticated connections. Anyone within radio range can hold it in a lockout loop and keep the owner from unlocking it — no pairing, no credentials. Assigned CVE-2025-15474."
status: "CVE-2025-15474 · assigned via VulnCheck"
tags: [IoT, BLE, Smart Lock, DoS, CVE]
repo: CVE-2025-15474
---

## Summary

This is a denial-of-service flaw in a commercial Bluetooth Low Energy (BLE) smart padlock. The lock
accepts **unauthenticated BLE connections with no limit**. By repeatedly opening connections to it,
an attacker within radio range interrupts the lock's keypad flow and forces it into a lockout state
roughly **every 10–15 seconds** — indefinitely, as long as the attack continues. The legitimate
owner is simply never given enough time to enter their PIN.

No pairing. No credentials. Nothing but being in range.

It was assigned **CVE-2025-15474** (assigned and published via VulnCheck, CWE-770: *Allocation of
Resources Without Limits or Throttling*).

## The root cause

Two design choices combine into the vulnerability:

- **No connection limits or throttling.** The lock will accept connection attempts as fast as they
  come, from anyone, without authenticating them. There's no backoff, no cap, no notion of an
  abusive client.
- **A static MAC address (no privacy addressing).** The lock always advertises under the same
  address, so it's trivial to identify and target repeatedly — and to track.

The lockout the owner experiences **isn't caused by wrong PIN attempts.** It's the BLE interference
itself: the flood of connections starves the keypad authentication flow, and the device responds by
locking out. The attacker never guesses anything.

## Why it's worth documenting

A lock has exactly one job, and this is a clean example of a physical-trust device with no real
security model on its radio interface. The failure isn't exotic — it's the *absence* of basic rate
limiting on an interface that anyone nearby can reach. That pattern shows up again and again across
cheap consumer IoT, which is why this kind of auditing matters: the device works perfectly until
someone in range decides it shouldn't.

## Status

Responsibly documented and assigned **CVE-2025-15474**. The proof-of-concept and full technical
detail are in the
[GitHub write-up]({% if page.repo %}https://github.com/{{ site.github_username }}/{{ page.repo }}{% endif %}).
