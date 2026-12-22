# Benchtop: A Self-Hosted Web Desktop, Published as a Prompt

**Date:** 2026-12-22 | **Version:** Benchtop 1.15.1 Ash

- **Try it:** [demo.boyolabstech.com/benchtop](https://demo.boyolabstech.com/benchtop) (made-up data, nothing to install, works on a phone)
- **Get it:** [github.com/BoyoLabs/benchtop](https://github.com/BoyoLabs/benchtop) (free)

![The Benchtop example: a system monitor, weather and notes in windows over a dark workshop wallpaper](desktop.webp)

## What it is

Benchtop is a desktop that runs in a browser and lives on your own server. One page gives you windows, a
taskbar, an app menu, 14 built-in apps and a lock screen. The services a homelab already runs open as windows
in it, and an AI agent drops down from the top of the screen, over whatever you're doing. The same page has a
separate layout for a phone.

It's in daily use at Boyo Labs. What's published isn't that installation, or its code. It's a **master prompt**:
one starting file and seventeen documents that an AI coding agent follows to build its user a Benchtop of
their own. To start, paste this to an agent that can write files and run commands on the machine:

```
Build me a Benchtop from https://github.com/BoyoLabs/benchtop. Clone it and read PROMPT.md first.
```

The agent asks some questions, looks at the machine, shows a plan, and waits for a yes before it changes
anything.

## Why a prompt and not an app

A web desktop is shaped by what's around it: which services are running, how they're started, how you sign in,
which AI you use. A packaged version of ours would mostly be a copy of our choices. A prompt can carry
the parts that should stay the same (how windows behave, what the lock has to enforce, what the console may
never do without asking) and leave the rest to the agent and the person it's working for. No two builds will
be identical.

## How it was made

- **Each document has the same three parts.** Intent says what the piece is for, Shape says exactly how it
  behaves, and Proof says how to check it. It's the
  [Intent / Shape / Proof model](../../ai-research/intent-shape-proof-prompt-model.md), stretched from one
  small prompt to a whole system.
- **The whole license is inside the prompt.** An agent that reads only the first file would never see a separate
  license. A small script builds the prompt from its parts plus the license text, so the two copies can't drift
  apart. The same script stops a release if version numbers disagree or a chapter is missing.
- **The example has no server behind it.** One script in the page takes the server's place and answers every
  request inside the visitor's browser, from a file of sample data. The console gives a fixed reply, and the
  page's own rules stop it from contacting any outside address.
- **The example is written for agents too.** It has a page that describes every screen in words, and the
  repository has screenshots, for agents that can't open a live page.

<img src="phone-console.webp" width="280" alt="The AI console on a phone, asking permission before it runs a command">

## What we found

- **Writing the prompt tested the original.** Describing the phone layout precisely enough for a stranger turned up
  two bugs in our own Benchtop. Both were fixed the same day, which is where the ".1" in 1.15.1 comes from.
- **A prompt needs a cold read.** Reading it from the top as somebody else's agent showed that the first file never
  said where the other files were. Nobody who already had the folder would have noticed.
- **A proxy can change your page.** The network service in front of the example added its own script to the page, and
  the page's security rules blocked it, with an error on every visit. One response header, `no-transform`,
  stopped it.

## What hasn't been proven

Nobody has built a Benchtop from this prompt from start to finish yet, so the final Proof is still open. Safari and
iPhones, servers that don't run Linux, and home-only networks are untested as well. The
[repository's README](https://github.com/BoyoLabs/benchtop#before-you-start) has the full list.

## Terms, in short

Free to use, change and share, but not to sell. It stays called Benchtop, shows the version it came from, and
credits Boyo Labs. A changed version that's shared says that it's a fork. The
[full license](https://github.com/BoyoLabs/benchtop/blob/main/LICENSE.md) is short.

---

*Boyo Labs — [www.boyolabstech.com](https://www.boyolabstech.com)*
