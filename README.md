# App Runtime Manager

**A local-first platform that detects, provisions, health-gates, runs, and rolls back arbitrary software projects, with candidate/promote self-updates and snapshot-based recovery to a last-known-good state.**

Point it at a folder. It works out how to run the project, gives it a place in a
library, and keeps it one click away. No servers, no accounts, no cloud.
Everything lives and runs on your own machine.

> The source for App Runtime Manager is private while I prepare it for a public
> release. This repo is a **technical case study** of its design and the
> engineering decisions behind it: the reliability model, the update/rollback
> story, and the tested privacy boundary, written so the interesting parts come
> through without the code.

> The discipline in here, health gates, rollback, tested boundaries, is the same
> discipline agent systems need before you can trust them, which is what my
> writing series
> [Agentic Platform Engineering](https://agentic-platform-engineering.hashnode.dev/)
> is about.

![The App Runtime Manager library: managed projects shown as cards, each with a health status dot](assets/library.png)

*The library: every project you manage as a card with a one-glance health status
dot, a launch away.*

---

## The problem

It's become easy to *generate* small applications and hard to *live with* them.
A coding agent will happily produce a working prototype in an afternoon. But a
folder of half-finished projects isn't software you can use. Each one needs the
right toolchain, the right start command, a free port, and a way to tell whether
it actually came up. So they rot in a directory, or they get run by hand in a
terminal until something breaks.

App Runtime Manager treats those projects the way a platform team treats
services: **detect how to run them, gate them on health before calling them
live, and make updates and rollbacks safe by construction**, but packaged as a
single-machine app instead of a cloud control plane.

It's the same reliability discipline I apply to production systems, aimed at the
software an individual builds for themselves.

---

## What it does

- **Imports any folder.** Detects the framework (Next.js, Vite, Remix, Node,
  Python, Go, Rust, or a static site), works out how to start it, and adds it to
  a library, without running anything until asked.
- **One-click launch, health-gated.** Starts a project as a supervised child
  process and waits for it to report healthy before handing back a live URL. A
  project that never becomes healthy never gets called "running."
- **Safe self-updates.** The manager can update itself in place. A new version
  starts as a *candidate* off to the side, gets health-checked, and only then
  gets *promoted*. A bad build is discarded automatically; the running system
  never goes down.
- **Rollback built in.** Both the binary and its data can be restored to the
  last known-good snapshot.
- **A tested privacy boundary.** The manager reads your project files locally,
  but what it's allowed to send off-machine is explicitly enumerated and
  enforced by tests, including a canary that proves managed project contents
  can't leak through the control plane.
- **Local by default.** Managed projects run under your own account; the
  manager's own network behavior is limited to documented loopback and
  self-update paths.

---

## See it in action

### Import, launch, and stop an app

![Importing a folder, launching it, waiting for the health gate, then stopping it](assets/import-launch-stop.gif)

*The full loop: import a folder, watch it get detected, launch it, wait on the
health gate, open the live URL, and stop it. The brief pause before "running" is
the health gate doing its job.*

### Self-diagnostics: the in-app smoke-test suite

![The smoke-test suite running on the Diagnostics page and reporting pass/fail](assets/smoke-tests.gif)

*The Diagnostics page runs the smoke-test suite against a live install and
reports the result, so the system can check itself, not just be checked in CI.*

---

## Architecture at a glance

The system is built from a few deliberately decoupled parts, each with one job
and a narrow contract with its neighbors:

![App Runtime Manager: high-level architecture](assets/architecture.png)

| Component | Role |
| --- | --- |
| **Supervisor** | The smallest, most stable piece. Keeps exactly one child (the engine) alive and health-gates binary swaps during an update. Knows nothing about your apps or data. |
| **Engine** | The workhorse. Registers, starts, stops, imports, and detects projects; protects its own dataset; serves the UI; updates itself. Every user action flows through its HTTP API. |
| **Web UI** | A React SPA embedded *inside* the engine binary, so refreshing the interface is just an engine update, with no separate front-end deploy and no app reinstall. |
| **Shell** | A thin native host that bundles and launches the engine + supervisor and supplies the few things a web page can't (e.g. the native folder picker). |
| **CLI** | A thin client for the engine's HTTP API. Anything the UI can do, the command line can too. |

The full mental model, the contracts between these parts and how updates,
rollback, and channels work, is in
**[docs/architecture.md](docs/architecture.md)**.

---

## Engineering decisions worth a look

The parts of this project I'd actually want to talk through are design
decisions, not lines of code:

- **Updates that can't take the system down:** candidate/promote with a health
  gate, so a bad update is a non-event.
- **Snapshot rollback for state, not just binaries:** the engine snapshots its
  data before an update so both code *and* data can return to last-known-good.
- **A privacy boundary that's declared *and* tested:** a static guard that fails
  the build if new outbound network primitives appear outside approved helpers,
  plus a behavioral canary that proves managed project contents don't leak.
- **Multi-channel isolation:** Production, Dev, and a disposable Fresh channel
  run side by side with separate bundles, ports, data directories, and sockets.
- **One HTTP front door:** UI and CLI are two clients of the same API; there's
  no privileged back channel, so building against the API is building against
  the whole product.

Each of these is written up in **[docs/decisions.md](docs/decisions.md)**.

---

## Privacy, made visible

Every managed project gets a **privacy posture** you can see and edit in the
product, backing the tested boundary described above.

![Editing a project's privacy posture in the app](assets/privacy-posture-edit.gif)

*Updating a project's privacy posture. The annotated Privacy Posture screens,
with descriptions of what each control means, are in
**[docs/decisions.md](docs/decisions.md#a-privacy-boundary-thats-declared-and-tested)**.*

---

## Tech & scale

| | |
| --- | --- |
| **Engine, supervisor, CLI** | Go (~20k lines) |
| **Interface** | React + TypeScript + Vite + Tailwind (~16k lines), embedded into the engine |
| **Native shell** | Tauri (Rust host) |
| **Testing** | ~45 Go test suites, including system, privacy-boundary, and self-update/rollback tests |
| **Build & CI** | Makefile-driven build/release/channel automation; CI quality gates on every change |
| **Platform (v1)** | macOS on Apple Silicon |

Built and shipped solo, end to end: detection and process supervision through
UI, self-update, and release automation.

---

## Status

Actively developed and pre-release. This case study reflects the design as of
the current build; the roadmap includes runtime egress enforcement for managed
apps (the current boundary covers the manager itself) and broader platform
support.

---

## License

The eventual public release is planned under the Apache License 2.0. This case
study is shared for evaluation; the implementation is private for now. Reach out
for a walkthrough.
