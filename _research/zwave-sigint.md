---
title: "Decoding Z-Wave from Raw IQ"
category: RF / SIGINT
date: 2026-10-27
summary: "Pulling structured smart-home commands out of thin air — a from-scratch Z-Wave demodulator that turns raw HackRF samples into decoded frames, maps the network, and flags devices still using the weak S0 security scheme."
status: "Open source · part of framework"
tags: [SIGINT, HackRF, Z-Wave, SDR, RF]
video: 4kijotAgCR4
repo: framework
---

## What this is

Z-Wave is the radio protocol behind a lot of smart locks, thermostats, and sensors. This is a
**passive receiver** for it, written from scratch: it takes the raw radio samples coming off a
HackRF and turns them back into the actual commands devices are sending each other — without a
Z-Wave radio, a vendor SDK, or ever transmitting. Everything here listens only.

It's one module of my larger [framework](https://github.com/{{ site.github_username }}/framework)
toolkit, and it's the piece I'm proudest of, because none of it is handed to you by a library —
the demodulation is implemented by hand.

## From samples to frames

A software-defined radio gives you raw **IQ samples** — a firehose of numbers describing the radio
energy in the band, with no notion of "bits" or "messages." Getting from there to a decoded command
is the whole problem. The demodulator does it in stages:

1. **Tune and capture.** Z-Wave in the US lives at **908.42 MHz**. The HackRF is parked there and
   the raw samples are streamed in.
2. **Recover the frequency wiggle.** Z-Wave encodes bits as small shifts in frequency (FSK). The
   code measures how the signal's phase turns from one sample to the next to recover that shift over
   time.
3. **Find the bit edges.** Knowing the data rate (40 kbit/s for the common mode), it slices that
   signal at the right spots to pull out individual **bits**.
4. **Find the start of a frame.** It scans the bit stream for Z-Wave's known start-of-frame marker
   and lines up on it.
5. **Rebuild and check the frame.** Bits are packed back into bytes, and each frame is verified with
   its checksum. **Only frames that pass the checksum are kept** — this is what separates real
   traffic from noise that happened to look frame-shaped.

What comes out the other side is a clean, validated Z-Wave frame: who sent it, who it was for, and
what command class it carried.

## Reading the network, not just the packets

A decoded frame on its own is a data point. The interesting part is what you can assemble from a
stream of them, passively, just by sitting in the room:

- **The network map.** Every frame names a home ID, a source node, and a destination node. Collect
  enough of them and you can draw the network — how many homes are in range, how many devices each
  has, and which devices talk to which.
- **Device roles.** The command classes in the traffic hint at what each node *is* — a door lock
  announces itself differently from a thermostat, a switch, or a sensor.
- **The security posture.** Z-Wave has two security schemes: the old **S0** and the newer **S2**.
  S0 has a well-known weakness. The tool flags which networks are still running S0 — i.e. which ones
  are using the breakable scheme — purely from passively observed traffic.

So without touching a single device, you can stand in range and learn: there are *N* Z-Wave networks
here, this one has a lock and three sensors, and it's still on the weak security scheme.

## Why it matters

This is SIGINT at the hobby-bench scale, and the point is the method. Writing the demodulator by
hand — instead of reaching for a decoder someone else wrote — is what makes the rest possible: the
network mapping, the role guessing, and the S0 detection are all things you can only do once you
genuinely own every step from raw samples to decoded command. The same approach carries over to the
other signals I work on.

<div class="callout">The video at the top walks through the tool decoding live Z-Wave traffic.</div>
