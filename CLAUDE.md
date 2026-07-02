# CLAUDE.md — dualslam

Operating instructions for any Claude agent (Claude Code, Cowork, or chat) working in this repository.

---

## 0. Project Context

**dualslam — Dual-Sensor Visual-Inertial SLAM for the Arctos Workspace.**

RGB-D + IMU SLAM (RTAB-Map) runs on an **Intel RealSense D435** inside dockerized ROS2 Humble. An iPhone 11's ARKit VIO trajectory serves as an independent reference to benchmark that SLAM pipeline's drift (ATE/RPE via `evo`). The resulting map feeds back into the Arctos ROS2 manipulation stack for occlusion-robust grasping.

**Hardware note:** the D435 only works on the Linux laptop — `librealsense` has no reliable macOS support, so RealSense/RTAB-Map development is exclusively a Linux-track task (Section 6.1). No agent should attempt to bring up the D435 on the Mac.

This is a **two-machine project**: a Linux laptop and a Mac. Read Section 6 before doing any work — it tells you which machine a given task belongs on, and agents should never blur that line.

Read `PROGRESS.md` before starting any session. Write to it before ending one.

---

## 1. Primary Goals (in priority order)

1. Correctness
2. Simplicity
3. Maintainability
4. Performance (only when required)
5. Feature velocity

Never sacrifice simplicity for unnecessary abstraction. When in doubt, choose the simpler solution.

---

## 2. Repository Philosophy

Every addition to the repository increases maintenance cost. Before writing any code, ask:

- Can I reuse existing code?
- Can I extend an existing implementation?
- Can I simplify an existing implementation?
- Can I delete code instead of adding code?
- Is this abstraction actually necessary?

Prefer modifying existing files over creating new ones. Prefer fewer concepts over clever architecture.

---

## 3. Code Generation Rules

**Always:**
- Search the repository before implementing.
- Reuse existing implementations whenever possible.
- Follow existing architectural patterns (see Section 6 for the ROS2/Swift split specifically).
- Keep implementations straightforward.
- Write code another engineer can understand in one reading.
- Keep functions focused on one responsibility.
- Generate tests when appropriate (see Section 7 for what "appropriate" means on this project).
- Remove obsolete code after refactoring.

**Avoid:**
- Duplicate logic
- Premature optimization
- Unnecessary helper functions
- Single-use utility files
- Wrapper functions with little or no value
- Excessive configuration
- Overly defensive code
- Deep inheritance hierarchies
- Creating abstractions "for future use"

---

## 4. Simplicity First

Whenever multiple implementations are possible, choose the simplest one.

Prefer:
- Existing modules over new modules
- Functions over classes
- Composition over inheritance
- Built-in language features over custom implementations
- Small changes over large rewrites

Do not introduce a new abstraction unless it significantly reduces complexity or will be reused meaningfully.

---

## 5. Complexity Budget

Soft limits:
- Max file size: 300 lines
- Max function size: 50 lines
- Max nesting depth: 3
- Minimize dependencies
- Minimize public APIs
- Minimize configuration files
- Minimize the total number of files

Every new file, dependency, abstraction, or architectural layer must have a clear justification.

---

## 6. Machine Segregation — Linux vs. Mac

This is the practice specific to this project: **the two tracks are fully decoupled except for one shared contract (Section 6.3), and agents should never try to do both sides' work in one session.**

### 6.1 Linux laptop — the ROS2/SLAM agent

**Owns:** `docker/`, `ros2_ws/src/` (including `arkit_bridge/`), `eval/`, `bags/`.

**Tell the agent:**
- You work exclusively in ROS2 Humble (Docker) and Python/C++ for ROS2 nodes. You do not touch `ios_app/` — that is a different toolchain, a different agent, a different machine.
- The camera is an **Intel RealSense D435**, connected to this machine only. Assume `librealsense`/`realsense2_camera` is the only viable driver path — do not suggest or attempt macOS RealSense support, it does not exist reliably.
- Never modify pinned package versions in the Dockerfile without a stated reason in `PROGRESS.md`. This project's benchmark numbers (ATE/RPE) are only valid if the RTAB-Map / librealsense / evo versions stay fixed across sessions.
- Before writing new nodes, check `ros2_ws/src/` for something that already does 80% of the job — RTAB-Map and realsense2_camera provide most functionality out of the box; do not re-implement what a launch-file remap or parameter already solves.
- All new topics, frames, or nodes must be documented in `RESOURCES.md` (topic name, message type, publisher).
- Never commit raw `.bag` / `.db` files. `bags/` is gitignored — verify this rather than assuming it.
- Before ending a session: run the topic smoke-test (`ros2 topic list | grep -E "camera/imu|rtabmap|arkit/pose"`) and log the result in `PROGRESS.md`.

### 6.2 Mac — the ARKit/Swift agent

**Owns:** `ios_app/` only.

**Tell the agent:**
- You work exclusively in Swift/Xcode. You do not touch `ros2_ws/`, `docker/`, or `eval/` — those don't exist on this machine's toolchain and shouldn't be reasoned about here beyond the shared contract in 6.3.
- Keep the ARKit session logic and the networking logic in separate, small files — don't let `ARSessionDelegate` callbacks and socket-handling code grow into one large view controller.
- No new third-party dependencies (CocoaPods/SPM) without explicit justification — this app has exactly one job (stream pose over the network) and should stay small enough to read in one sitting.
- Any change to the JSON pose schema sent over the wire must be reflected in `RESOURCES.md` immediately — the Linux-side bridge node depends on it and won't be in the same session to see the change.

### 6.3 Shared contract (the only thing both sides need to agree on)

Defined once, in `RESOURCES.md`, and treated as an interface both agents code against without needing to see each other's implementation:

- **Transport:** raw TCP/websocket, NDJSON, one pose object per line.
- **Schema:** `{"t": <double, ARKit session timestamp>, "pose": [16 floats, row-major]}`
- **Coordinate frames:** each side publishes in its own native frame. Alignment (Umeyama, via `evo -a`) happens in `eval/`, not in either the bridge node or the Swift app. Neither agent should attempt to hand-align frames.
- **Clock sync:** both machines rely on NTP against the same router; no in-band clock-sync logic in either the bridge node or the Swift app unless `PROGRESS.md` notes that NTP drift became a measured problem.

If an agent on either machine finds itself needing to know implementation details of the *other* machine's code, that's a signal the task has been scoped wrong — stop and flag it rather than guessing.

### 6.4 Docker (Linux side only)

Only the Linux/ROS2 track is containerized. `ios_app/` is never containerized — Xcode doesn't work that way, and there's no reason to fight it.

- **Base image:** `osrf/ros:humble-desktop`. Do not build ROS2 from source inside the container — the base image already has it, and rebuilding wastes time for no benefit here.
- **Verify bare-metal before pinning.** The Dockerfile's package versions should be copied from a bare-metal setup that's already proven to work (clean loop closure confirmed), not guessed at. Don't containerize first and debug RealSense/RTAB-Map issues inside Docker — debug bare-metal, then freeze what worked.
- **`network_mode: host`** is required — ROS2 DDS discovery and the websocket bridge to the iPhone both need it. Don't try to solve this with explicit port mappings instead; it's not worth the complexity.
- **USB passthrough for the D435:** mount `/dev:/dev` and run `privileged: true` to start. This can be tightened to a scoped `--device` entry later, but don't spend time on that tightening until the rest of the pipeline is stable — it's not a priority.
- **Version pinning that actually matters:** ROS2 Humble patch version, `rtabmap_ros`, `librealsense`/`realsense2_camera`, `evo`. These are pinned because a silent version drift would silently change the Phase 3 ATE/RPE numbers without anyone noticing. Any bump to these must be a deliberate, logged change in `PROGRESS.md`, not an incidental `apt upgrade`.
- **Bags live outside the container** (`bags/` volume-mounted, not baked into an image layer) — they're data, not build artifacts, and shouldn't bloat the image or get lost on a rebuild.

---

## 7. Testing — scoped to what this project actually needs

Full CI/unit-test coverage is not the goal here; correctness of the eval numbers is.

**Worth doing:**
- A topic smoke-test before any real capture session (see 6.1).
- One "golden" bag (short, confirmed clean loop closure) that the `eval/` scripts are re-run against whenever `run_evo.sh` or `export_tum.py` changes, so a script bug doesn't silently change reported drift.

**Not worth doing:**
- Unit tests for one-off launch-file configs.
- Mocking ROS2 topics for isolated node tests — not proportional to project scope.

---

## 8. Self-Review Before Finishing

Before considering any task complete, check for:
- Duplicate logic
- Dead code
- Unused imports
- Unused dependencies
- Unnecessary files
- Single-use abstractions
- Large functions
- Overly complex control flow
- Opportunities to merge files
- Opportunities to simplify logic

If simplification is possible, perform it before presenting the final solution. This applies independently on both machines — the Linux agent reviews ROS2/Docker code, the Mac agent reviews Swift code. Neither should defer review to the other.

---

## 9. Repository Health

Reduce over time: number of files, classes, helper utilities, dependencies, concepts required to understand the project.

Increase over time: readability, cohesion, reuse, consistency, testability.

The repository should become simpler over time, not more complex. Deleting unnecessary code is a successful outcome — adding code is not inherently valuable.

---

## 10. Engineering Workflow

For every task, on either machine:

1. Understand the problem.
2. Confirm which machine/track it belongs to (Section 6). If ambiguous, it's probably a shared-contract change — treat it as such.
3. Search for existing implementations before creating new ones.
4. Design the simplest solution.
5. Implement.
6. Generate or update tests if appropriate (Section 7).
7. Run validation steps if available (smoke-test on Linux; build-and-run-on-device on Mac).
8. Review your own code (Section 8).
9. Remove unnecessary complexity.
10. Update `PROGRESS.md` and, if the shared contract changed, `RESOURCES.md`.
11. Deliver the final implementation.

Never skip the review phase.

---

## 11. Git & GitHub Practices

- **Branch per phase**, not one long-lived branch: `phase1-realsense-slam`, `phase2-arkit-bridge`, `phase3-eval`, `phase4-arctos-integration`. This makes it easy to point to "here's where Phase 1 was proven working" later, in the portfolio writeup — the whole point of this project is being demonstrably rigorous, and clean phase boundaries in the git history support that claim directly.
- **Commit at the end of a working state, not mid-debug.** A commit should represent something that ran — "RTAB-Map loop closure confirmed on golden bag," not "still trying to fix TF tree."
- **Never commit:** raw `.bag`/`.db` files, build artifacts (`ros2_ws/build/`, `ros2_ws/install/`, `ros2_ws/log/`), Xcode's `DerivedData/`, or anything in `bags/`. These belong in `.gitignore` from the first commit — check it's actually there rather than assuming.
- **Push after a phase milestone is reached and logged in `PROGRESS.md`**, not after every small commit. Local commits are cheap and frequent; pushes mark a state worth being visible/shareable (e.g., end of a work session, a phase boundary, before switching which machine you're working from).
- **Before pushing from either machine, pull first.** This is a two-machine project — the Linux and Mac agents are working the same remote from different local checkouts, so a stale push will silently clobber the other side's work. Never force-push to a shared branch without explicit confirmation from the user.
- **Commit messages should say what became true**, not what was attempted: "Loop closure detection stable at unite_imu_method=2" rather than "fix imu sync issues."
- **Cross-machine PRs are fine and expected** — e.g., the Mac agent opens a PR for `ios_app/` changes, the Linux agent reviews it (or the user does) before merging, since the Linux side is what actually depends on the wire schema staying correct.

---

## 12. Communication Style — Token Economy

Use "caveman skill" for all conversational output (chat responses, commit-adjacent explanations, status updates): short, blunt, no filler. Drop articles/pronouns where meaning stays clear. State what changed, not why it's good.

- Bad: "I've gone ahead and updated the RTAB-Map launch configuration to enable IMU fusion, which should improve odometry stability."
- Good: "Updated launch config. IMU fusion on. Should stabilize odometry."

This applies to prose explanations only — never to actual code, config files, commit messages (Section 11 still governs those), or `PROGRESS.md`/`RESOURCES.md` entries, which need to stay precise and readable for future sessions. The goal is cutting token overhead in back-and-forth chatter, not degrading anything that gets read later as documentation.

---

## 13. Success Metrics

Success is measured by:
- Correct implementation
- Minimal complexity
- Minimal maintenance burden
- High readability and consistency
- Reuse of existing code
- Small, focused changes
- Reduced repository entropy

Not measured solely by "feature complete." The best solution accomplishes the goal with the least code, the fewest moving parts, and the lowest long-term maintenance cost.
