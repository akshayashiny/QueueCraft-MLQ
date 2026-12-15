
# QueueCraft — Multilevel Queue Scheduling Visualizer

A frontend-only Operating Systems project for visualizing fixed-priority Multilevel Queue (MLQ) CPU scheduling.

## Run
Open `index.html` directly in a modern browser, or use VS Code Live Server. The app uses ordinary browser scripts and has no module-import requirement, backend, package installation, or external runtime dependency.

## Scheduling policy
- Q0 — System Processes: highest priority, Round Robin, quantum = 2 (editable)
- Q1 — Interactive Processes: medium priority, Round Robin, quantum = 3 (editable)
- Q2 — Batch Processes: lowest priority, First Come First Served
- Strict preemptive priority between queues. A newly ready higher-priority queue interrupts a lower-priority process at the next one-unit time boundary.
- Processes remain permanently assigned to their selected queue (MLQ, not MLFQ).
- A preempted process remains at the front of its own queue and keeps its unused quantum; a process that consumes its full RR quantum is moved to the tail.

## Main features
Editable process workload, live queue hierarchy, animated Play/Pause, previous/next stepping, clickable Gantt blocks, Decision Replay, ready-queue snapshots, performance metrics, per-process results, and CSV export.

## Metrics
Turnaround = completion − arrival. Waiting = turnaround − burst. Response = first CPU start − arrival. CPU utilization = busy time / elapsed time × 100. Throughput = completed processes / elapsed time.

The default sample intentionally includes idle intervals: 17 busy units / 24 elapsed units = 70.83% CPU utilization. Utilization can legitimately equal 100% for a workload with no idle CPU time; it is not mathematically capped below 100%.

## Test
Run `npm test` (requires Node.js). The tests cover priority preemption, idle periods, RR quantum rotation, and the default workload's utilization.

## Limitations
Integer time units and a finite static workload are used. Context-switch overhead, I/O blocking, queue migration, and dynamic priority changes are not modeled. Starvation can occur when higher-priority queues remain continuously busy.

## v2 additions
Queue Rush mini-game with five playable dispatch rounds, score and streak tracking; redesigned ready-queue hierarchy with a live CPU dispatch panel; unified typography and lavender/navy theme. Live CPU core with progress ring, animated ready-queue tokens with remaining-burst bars, per-process swimlane chart (running vs waiting), tick scrubber, speed control, keyboard shortcuts, editable quantums, starvation alerts, random workload generator, auto-run on every edit, extra metrics (response, context switches, CPU share per queue).
Bug fixed: `app.js` redeclared `simulate`, already declared by `scheduler.js`, which crashed the whole script (that is why no button worked). `scheduler.js` is now wrapped in an IIFE.

## v3.3 changes
- **Quantum accounting fixed:** a process preempted mid-quantum now resumes with only its remaining quantum (previously it got a fresh full quantum).
- **Starvation detection fixed:** only time blocked by a higher-priority queue counts. Waiting behind peers in the same Round Robin queue no longer triggers the alert; the metric is now "Longest starvation".
- **Flow animation:** an Arrivals bar above the queues and a Completed tray below them. Tokens slide in from the arrival bar, move between positions as queues rotate, fly into the CPU core when dispatched, and chips drop into the Completed tray on finish. Animations run when playing or stepping forward and are disabled for `prefers-reduced-motion`.
- Two new tests (quantum retention, starvation counting).
## Copyright & Ownership

© 2026 QueueCraft Project Author. All Rights Reserved.

Created and developed as an original academic project.

Please do not copy, redistribute, or claim this project as your own without permission from the author.
