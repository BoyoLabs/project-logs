# Intent / Shape / Proof: A Compressed Prompt Model - 2026-09-10

*Living entry — this tracks the development of a prompt-engineering practice over
time, not a single completed experiment. Expect this file to grow as the model
gets tried against real work and revised.*

## Context & Intent

The existing default working pattern here is a heavier context-engineering loop:
ideate with the AI, let it draft a full spec sheet from that conversation, then
use the spec sheet itself as the prompt that drives the actual build. That works
well for larger or ambiguous builds, but it's overkill for a lot of smaller,
well-understood requests — a spec-sheet round trip for a one-off script or a
small feature is more ceremony than the task needs.

The question this entry starts from: what would a single natural-language prompt
need to contain to hit the same *completeness* as a spec sheet, without actually
being one? Not a template to fill out mechanically, but a short list of the few
things that, if missing from a prompt, reliably cause rework — scope guessed
wrong, a missing edge case, no way to tell if the result is actually right.

## Why Prompt Engineering, Not More Context Engineering

The spec-sheet workflow above is itself a form of context engineering — the AI
does most of the structuring, turning an open conversation into the eventual
build prompt. That's a genuinely useful pattern and isn't being replaced here.
But it also hands the shaping work to the AI by default, which raises a real
question as agentic engineering keeps maturing as an actual skill: if letting
an AI generate its own spec becomes the default move, what's left as the
*developer's* skill in the loop?

The position this framework is testing: prompt engineering isn't obsolete just
because context engineering now sits on top of it — it's the layer underneath
it. Something still has to generate that context in the first place, and doing
that well, especially *iteratively* (refining a prompt across attempts rather
than accepting whatever the AI drafted on the first pass), is what keeps the
power with the developer instead of delegating the framing itself away.
Context engineering being more hands-off isn't a knock against it — it's just
a different point on the same spectrum, and one that still needs a framework
underneath it to generate context from. Intent/Shape/Proof is an attempt at
naming that underlying skill directly, as something practiced on its own
rather than always mediated through an AI-generated spec sheet.

## Not Just a First-Pass Tool

Nothing about Intent/Shape/Proof is scoped to a first pass. The three-part
shape is a standard for clarity and precision, not a one-time onboarding
step — the same structure applies to adding a feature, removing one, or
iterating on something that already exists, not just standing up something
new from nothing. Taking one pass at a build with it doesn't mean the model
gets set aside once real iteration starts; if anything, that's where it's
meant to keep earning its keep.

That sharpens the "layer underneath context engineering" point from the
previous section: iterative prompt engineering isn't just a fallback for
when a one-shot spec sheet falls short — it's arguably where agentic
engineering has actually been heading all along, context engineering
included. The goal was never to have an AI draft a spec sheet, one-shot the
project from it, and be done. It's to work *with* the AI as a tool, prompt
to prompt, each one clear enough on its own that neither side has to fill
gaps with guesswork. If the real power is in the iteration rather than in
getting lucky on the first pass, prompt engineering isn't secondary to
context engineering — it's at least as important, since every round of that
iteration is itself a prompt that needs the same clarity the first one did.

## The Framework

Landed on three parts, each answering a different question a prompt otherwise
leaves implicit:

**1. Intent — why/where.** The outcome (what "done" looks like, described as
behavior rather than implementation) plus the context it has to sit inside
(existing system, stack, constraints). Without this, the AI has no frame to
judge its own output against beyond the literal words of the request.

**2. Shape — what, exactly.** The interface (inputs/outputs, data shapes), an
explicit scope boundary (what's deliberately *not* included), and the edge cases
that actually matter. This is the densest of the three and the one most often
skipped — without an explicit boundary, an AI tends to fill the gap with guesses,
usually toward over-building rather than under-building.

**3. Proof — how we'll know.** A concrete verification step: a command to run, a
manual check, an expected result. Turns the prompt into something falsifiable
instead of a vibe — there's a defined moment where "done" gets checked against
something other than a feeling.

Short form: **Intent → Shape → Proof**, or plainer — *why/where, what exactly,
how we check.*

This condenses six underlying elements (outcome, context, interface, scope
boundary, edge cases, verification) into three labeled buckets that are easier
to hold in mind and easier to write into a single natural-language prompt without
it reading like a form.

## First Trial: Controller Tester

Same day, ran the framework against a real request. The prompt as given:

> **Intent:** Make an app on demo that tracks joystick and buttons of a Steam
> Deck (or any controller) to check for stick drift and button responsiveness.
> **Shape:** A white outline of a Steam Deck on a dark-grey backdrop that
> instantly tracks button usage and highlights white when a button is pressed,
> and a little white dot that tracks trackpad/stick movement.
> **Proof:** Visit from a Steam Deck and start pressing buttons — if there's
> on-screen responsiveness pretty much immediately, that's a success.

All three parts translated directly into build decisions with no back-and-forth
needed to fill gaps — which is exactly the thing this framework is supposed to
buy back from the heavier spec-sheet loop:

- **Intent** settled the mechanism on its own: "tracks joystick and buttons ...
  responsiveness" only really has one answer in a browser — the Gamepad API,
  polled once per animation frame, since the spec has no press/release events
  to listen for. No ambiguity about server logic either — Intent said nothing
  about persistence or history, so this stayed a client-only page, matching the
  existing demo hub's established pattern of self-contained static demos.
- **Shape** did the most work. "White outline on dark grey, highlights white
  on press, a dot for stick/trackpad movement" is specific enough to build
  directly — it settled the whole visual language in one sentence. It also
  surfaced the one real open question in the build: the standard Gamepad API
  button/axis mapping has a defined slot for both sticks but *no* defined slot
  for a Steam Deck's trackpads or back-grip buttons. That's a real gap Shape
  didn't and couldn't resolve — not a flaw in the prompt, just the edge of
  what's knowable without the actual hardware in hand. Handled it by drawing
  only the standard-mapping controls on the outline itself, and surfacing
  anything reported outside that (extra buttons/axes, whatever a given
  mapping actually exposes) as generic labeled readouts instead of guessing at
  a physical position for them.
- **Proof** was unambiguous and, importantly, not something I can run myself —
  it names a specific physical device and a specific human action ("visit from
  your Steam Deck, press buttons"). That's a real limit worth naming: Proof
  makes a prompt falsifiable, but only by whoever can actually perform the
  check. Verified everything short of that myself (routes serve, page loads,
  correct HTTP status locally and through the public tunnel) — the actual
  Proof step is still pending his on-device test as of this writing.

Built as a new page on the demo-hosting service, alongside the existing
Three.js/simulation demos there: an SVG Steam Deck outline wired to
`navigator.getGamepads()` via a `requestAnimationFrame` poll loop, standard
17-button/4-axis mapping drawn on the diagram, a numeric stick/trigger readout
underneath (a value that won't settle near zero at rest is the actual
drift signal, more reliable than eyeballing the dot), and a raw-info panel that
surfaces the gamepad's reported `id`/`mapping` plus any button or axis index
beyond the standard set.

## Status

Framework held up well for a well-scoped single-feature build — the three parts
mapped cleanly onto build decisions with no clarifying round-trip required. The
one limit found isn't in the framework itself: Proof can specify a check but
can't perform one that requires physical hardware or a human.

**On-device result: it does not work correctly on a real Steam Deck.** The
specific failure mode wasn't chased down, deliberately — this trial is meant to
show what one unrefined prompt actually gets you, not a debugged final tool, so
the build was left exactly as the one-shot produced it rather than iterated
toward a fix. The demo page itself now says so directly, with the original
prompt and the build's own pre-test caveat (the standard Gamepad API's blind
spot around Deck-specific trackpads/back-grip buttons, called out above, before
any device confirmed whether that blind spot was actually the problem)
reproduced on the page so a visitor isn't left assuming the tool is finished or
that the failure is unexplained.

**Actual finding for the framework itself:** Intent and Shape translated
cleanly into a working build with zero clarifying back-and-forth — that part of
the trial succeeded. Proof is where a one-shot hits its real ceiling: naming a
concrete check is necessary but not sufficient, because a single pass has no
mechanism to act on what that check reveals. Closing that loop (build → real
Proof → fix → re-check) is iteration by definition, which a one-shot prompt
structurally can't include. Worth remembering next time this framework gets
used for something hardware- or environment-dependent: budget for at least one
iteration round after the first Proof check, rather than expecting the first
pass to already be the last one.

Framed the right way, though, that's not really a failure of the framework —
it's a clarification of what it's actually for. No single one-shot prompt is
going to take a real project end to end, this one included; getting the
controller tester to actually look and work the way it's meant to would still
take real follow-up work. What Intent/Shape/Proof demonstrably did do, in one
pass, is close off the vagueness that would otherwise force an AI to start
guessing or stop and ask: Intent settled the mechanism, Shape settled the
visual language and the boundary of what's in/out, and even where Proof
couldn't be run itself, naming it meant there was no ambiguity about what
"done" would even mean once someone could check it. That's the honest value
of this framework — a genuinely strong, opinion-free starting point that
removes guesswork and preference-asking from the first pass, not a shortcut
past the iteration real projects still need.

---

*Boyo Labs — [www.boyolabstech.com](https://www.boyolabstech.com)*
