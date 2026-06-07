# Engineering decisions

A few design choices in App Runtime Manager are worth more than the code that
implements them. This is the short tour I'd give of the decisions I care about:
what the problem was, what I chose, and why. It accompanies the
[case study README](../README.md) and the [architecture overview](architecture.md).

---

## Updates that can't take the system down

**Problem.** The manager needs to update itself, but it's also the thing keeping
your apps running. A naive in-place replace means every update is a chance to
brick the running system.

**Decision.** Model self-update as **candidate, health gate, promote**, the same
shape as a blue-green/canary deploy, run locally:

1. The new version starts as a **candidate** alongside the current one.
2. It has to pass a **health gate** before it's eligible to take over.
3. Only a healthy candidate is **promoted**; an unhealthy one is discarded and
   the current version keeps serving.

**Why it matters.** A bad build becomes a non-event instead of an outage. The
supervisor, the smallest and most stable component, owns the binary swap, so the
risky operation is handled by the part least likely to change. This is the same
"nothing is live until it's healthy" quality gate I apply to production
services, reduced to a single machine.

---

## Snapshot rollback for state, not just binaries

**Problem.** Rolling back a binary is easy. Rolling back *state* is the hard
part: an update that migrates or corrupts data can't be fixed by just swapping
the executable back.

**Decision.** The engine **snapshots its dataset before an update**, so both the
binary *and* the data can be restored to the last known-good state. Rollback
returns the system to a coherent point, not a new binary pointed at damaged
data.

**Why it matters.** It makes "undo" a real guarantee rather than a hope, and it
keeps the recovery story honest: last-known-good means the whole state, not half
of it.

---

## A privacy boundary that's declared *and* tested

**Problem.** The manager is the meta-layer above every project it runs. It has
to read your project files locally to detect, build, and launch them. If the
manager itself leaked those bytes off-machine, every managed project's privacy
would be compromised through the back door.

**Decision.** Treat the manager's own network behavior as a first-class part of
the privacy posture, and make it **enforceable rather than aspirational**:

- **A documented egress inventory.** Every approved outbound path (loopback
  health checks, peer-channel coordination, and pull-shaped self-update fetches)
  is routed through a small set of explicit helpers and written down. There are
  no ad-hoc network calls.
- **A static guard in the test suite.** A test scans the engine, supervisor, and
  CLI source for new outbound network primitives outside the approved helpers
  and **fails the build** if one appears. New egress can't be added silently; it
  has to go through the front door and update the inventory.
- **A behavioral canary.** A test registers a managed project containing a
  unique marker string, exercises the manager, and asserts that the marker never
  appears in the manager's outbound traffic. It proves managed contents can't
  leak *in practice*, not just in policy.
- **A guard for future model/network crossings.** Any future feature that would
  send managed bytes across a model or off-machine boundary has to pass through
  an explicit, opt-in guard that records the crossing as an append-only fact.

**Why it matters.** Privacy claims are only worth what enforces them. Turning the
boundary into build-breaking tests is the same instinct as gating releases on
quality metrics: encode the invariant so a regression is caught by CI, not by a
user after the fact.

### The boundary, in the product

The posture isn't just enforced in tests; it's surfaced in the UI so a person
can see and set it per project.

![The Privacy Posture page](../assets/privacy-posture-overview.png)

![A project's privacy posture in detail](../assets/privacy-posture-detail.png)

A short clip of editing a project's posture is at the top of the
[case study README](../README.md#privacy-made-visible).

---

## Multi-channel isolation

**Problem.** I need to run a stable copy, a work-in-progress copy, and a
throwaway clean-first-run copy of the manager, on the same machine, at the same
time, without them stepping on each other's ports, data, or state.

**Decision.** Make **channel** a first-class concept. Production, Dev, and Fresh
each get their own app bundle, port, data directory, and supervisor socket, so
they're isolated on everything that could collide. A **drift check** keeps the
channel definitions and the build scripts from diverging.

**Why it matters.** It makes dogfooding safe. I can test an unreleased build in
Dev while relying on Production, and reset Fresh to reproduce a true first-run
experience, without the fear that testing will corrupt real data.

---

## One HTTP front door

**Problem.** It's tempting to give the UI a privileged internal path and leave
the "public" API thinner. That path rots: the two drift, and the API becomes a
second-class citizen.

**Decision.** The UI and the CLI are **two clients of the same engine HTTP API**.
There's no privileged back channel. Building against the API is building
against the whole product.

**Why it matters.** It keeps the API honest and complete, makes the system
scriptable and testable from the outside, and means the CLI is never an
afterthought: it exercises exactly what the UI does.

---

## The through-line

These decisions share one instinct: **encode the guarantee so the system
enforces it, instead of trusting discipline.** Health gates decide what's live,
snapshots make rollback real, tests make the privacy boundary un-bypassable, and
channels make isolation structural. That's the same engineering rigour I bring
to production platforms, applied here to software running on a single laptop.
It's also the core of what my
[Agentic Platform Engineering](https://agentic-platform-engineering.hashnode.dev/)
series calls verification: put something in the loop that can say no, and don't
call anything done until it has.
