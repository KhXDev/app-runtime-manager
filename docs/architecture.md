# Architecture

This document describes how App Runtime Manager is put together at a conceptual
level: the pieces, the boundaries between them, and the contracts they rely on.
It's meant to give a mental model, not a line-by-line map.

## The big picture

App Runtime Manager is a local-first system: everything runs on your machine,
and the pieces are deliberately small and decoupled so each has one job and a
narrow contract with its neighbors.

![App Runtime Manager: high-level architecture](../assets/architecture.png)

There are two long-lived processes, a **supervisor** and an **engine**, plus a
**web UI** the engine serves, a **native shell** that hosts them, and a **CLI**
that talks to the engine. The projects you manage run as child processes one
level below the engine.

## Components and their responsibilities

**Supervisor** is the smallest, most stable piece. It keeps exactly one child
process (the engine) alive, restarts it if it crashes, and handles binary swaps
during an update by health-gating a new candidate before promoting it. It knows
nothing about your apps, your data, or the UI. This isolation is intentional:
the thing responsible for keeping the system up isn't entangled with the things
most likely to change.

**Engine** is the workhorse. It registers apps, starts and stops them, detects a
project's framework on import, protects its own dataset, serves the web UI, and
updates itself. Everything a user does flows through the engine's HTTP API. It
manages your apps as child processes and health-gates each one before reporting
it as running.

**Web UI** is a single-page app that the engine serves directly; it's embedded
into the engine binary at build time. Because the interface ships *inside* the
engine, refreshing the look or behavior of the UI is just an engine update.
There's no separate front-end deployment and no native-app reinstall.

**Native shell** is a thin host built with Tauri. It bundles the engine and
supervisor, starts them, waits until the engine is healthy, then shows the
engine's UI. It also provides the few things a web page can't do on its own,
such as the native folder picker. It's intentionally thin: most product
behavior lives in the engine, not the shell.

**CLI** is a thin client for the engine's HTTP API. Anything you can do in the
UI you can also drive from the command line; both speak to the same engine.

**Managed apps** are the projects *you* import. The system reads them locally to
detect how to run them, launches them as child processes, and watches their
health. It doesn't sandbox them: managed apps run with your account's
privileges.

## The contracts that hold it together

The decoupling works because the seams between pieces are narrow and explicit:

- **Process-supervision contract.** The supervisor supervises any child that
  starts on the port it's told to use and reports readiness at a health
  endpoint. The engine is simply the child that honors this contract; the
  supervisor doesn't need to understand anything else about it.
- **Health gating.** Nothing is "live" until it reports healthy. This applies
  both to the engine (gated by the supervisor) and to managed apps (gated by the
  engine). A thing that never becomes healthy never receives traffic.
- **HTTP API as the single front door.** The UI and the CLI are two clients of
  the same engine API. There's no separate "admin" path; building against the
  API is building against the whole product.
- **Local IPC and loopback only.** Traffic between the shell, supervisor,
  engine, and CLI stays on the local machine (loopback HTTP and Unix sockets).
  What the control plane may and may not send off-machine is spelled out in the
  [engineering decisions](decisions.md#a-privacy-boundary-thats-declared-and-tested).

## Updates and rollback

The system can update itself while running. The guiding principle is that an
update must never take the running system down:

1. A new version is built and started as a **candidate**, off to the side.
2. It must pass a **health gate** before it's allowed to take over.
3. Only a healthy candidate is **promoted** to live; an unhealthy one is
   discarded and the current version keeps serving.
4. Both the binary and the engine's **data** can be **rolled back** to the last
   known-good state.

The supervisor owns the binary swap; the engine owns snapshotting its data
before an update so it can be restored. The net effect is that a bad update is a
non-event: the previous version simply stays live.

## Channels

The system can run as more than one isolated **channel** on the same machine:
Production, Dev, and Fresh. Each channel is fully isolated on everything that
must not collide: its own app bundle, its own port, its own data directory, and
its own supervisor socket. This lets a day-to-day install, a work-in-progress
install, and a disposable clean-first-run install run at the same time without
interfering. A drift check keeps the channel definitions and the build scripts
in sync.
