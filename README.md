# Aegis Observer Engine — 72-Hour Multi-Agent Stress Test

Aegis is a bare-metal C++17 telemetry and anomaly-detection firewall engineered for autonomous AI agent swarms.

This repository contains the time-locked 72-hour trial static libraries (`lib/libaegis_linux.a` and `lib/libaegis_mac.a`), integration headers (`include/`), and a transparent multi-agent stress harness (`main.cpp`) that simulates a zero-trust environment.

---

## The Architectural Thesis

### The I/O Serialization Tax in Agentic Workflows
Standard enterprise agent architectures fail at the observability layer. Monitoring the non-deterministic state space of probabilistic agents with synchronous, inline logging introduces a severe I/O serialization tax. Logging complex reasoning loops synchronously creates an observer effect: the telemetry itself degrades compute throughput and alters the latency of the system it attempts to measure.

### The Bare-Metal Solution: Out-of-Process Telemetry
Aegis strictly separates the **Execution Path** from the **Diagnostic Path**.

Instead of inline blocking, Aegis operates out-of-process via a lock-free shared-memory ring buffer. It passively caches an agent's rolling execution cycles with nanosecond overhead on the happy path and flushes the causal forensic sequence to disk only when an anomaly or execution invariant trips—ensuring zero latency drag on the host application.

Sitting between your application layer and upstream LLMs, Aegis acts as a microsecond-latency circuit breaker that intercepts runaway loops, token bloat, and multi-agent deadlocks before they exhaust API budgets or crash local infrastructure.

---

## Capabilities & Anomaly Detection

Aegis evaluates real-time telemetry across **65,536** concurrent agents without network latency or blocking mutexes, flagging and intercepting critical failure states:

### 1. Repetition & Logic Traps
* **Unresolved Loop Traps:** Detects agents stuck in infinite loops, including those permuting tool arguments slightly on every turn.
* **Action Thrashing:** Identifies A-B-A oscillation where an agent bounces between two actions without forward progress.
* **Zombie Streaks:** Tracks consecutive execution failures (e.g., hallucinated file paths or broken JSON) to halt agents banging against a failure wall.

### 2. Context Window & Memory Protection
* **Context Hemorrhage:** Detects sudden, massive spikes or drops in prompt tokens (e.g., dumping an unbounded server log into a scratchpad).
* **Payload Floods (Data Bombs):** Flags and bounds oversized payload returns to prevent Out-Of-Memory (OOM) application crashes.

### 3. Temporal & Swarm Anomalies
* **Cognitive Stalls (Apology Spirals):** Applies a dynamic time budget to cut off agents generating conversational text instead of executing required tools.
* **Velocity Spikes:** Identifies unthrottled local compute loops (sub-50ms turnarounds) spinning CPU cycles without valid I/O.
* **Swarm Deadlocks:** Detects zero-entropy ping-ponging across multi-agent workflows (e.g., Agent A and Agent B trapped in an infinite query/reject cycle).

---

## Architecture: Production vs. 72-Hour Trial Harness

To reduce evaluation friction, this repository ships a single-process **Trial Harness**. Note the distinction between this local benchmark and a production deployment:

### 1. True Production Deployment (POSIX Shared Memory IPC)
In production, Aegis runs as a standalone, out-of-process background daemon. We intentionally avoid OS-level hooking (`eBPF`, `ptrace`, `LD_PRELOAD`) because kernel context switches violate our 1.4-nanosecond latency target.

* **The Observer (Standalone Daemon):** Allocates the MPSC ring buffer in physical RAM via `shm_open` and `mmap`.
* **The Producer (Host AI Agent):** Does not initialize the Aegis engine inside `main()`. It includes a lightweight producer header, attaches to the shared-memory mailbox, and pushes a 64-byte struct at each tool-call boundary:

```cpp
#include "aegis_producer.hpp" // Lightweight producer header (no heavy engine)

int main() {
    // 1. Connect to the shared memory ring created by the standalone Aegis daemon
    AegisProducer producer("/aegis_ring");

    // ... AI Agent runs normal logic ...

    // 2. Explicit instrumentation: push a 64-byte struct into RAM in ~1.4ns
    producer.push_event(tool_call_data);

    return 0;
}
```

* **Crash Guarantee:** Because telemetry lives in POSIX shared memory independently of the host process, an abrupt `OOM-kill`, `Segfault`, or `SIGKILL` leaves the RAM segment intact for the standalone daemon to drain with zero telemetry loss.

### 2. The 72-Hour Trial Evaluation (Single-Process Harness)
To let evaluators test the lock-free ring buffer and anomaly detection immediately without configuring multi-process POSIX IPC daemons, this repository compiles the simulated agents (`main.cpp`) and the Aegis consumer core (`libaegis_*.a`) into a single executable.

`main.cpp` launches **3 concurrent threads**—a Normal Agent, a Hacker injecting spoofed tokens and replay anomalies, and a Spammer running a 10,000-event DDoS loop—to prove the ring buffer absorbs high-frequency abuse in $O(1)$ time without host I/O drag.

---

## How to Run the Stress Test

### Package Contents

| Path | Platform | Description |
| :--- | :--- | :--- |
| `lib/libaegis_linux.a` | Linux (`x86_64`) | 72-hour time-locked static library |
| `lib/libaegis_mac.a` | macOS (Apple Silicon / `arm64`) | 72-hour time-locked static library |
| `include/` | All | C++17 integration headers |
| `main.cpp` | All | Multi-agent anomaly & DDoS stress harness |

### 1. Compile the Stress Harness

**Linux (`x86_64`):**
```bash
g++ -std=c++17 -O3 main.cpp -I./include lib/libaegis_linux.a -lpthread -lrt -o aegis_test
```

**macOS (Apple Silicon / `arm64`):**
```bash
clang++ -std=c++17 -O3 main.cpp -I./include lib/libaegis_mac.a -o aegis_test
```

### 2. Execute the Anomaly Simulation
```bash
./aegis_test
```
Watch the terminal output as Aegis drops spoofed tokens, blocks replay attacks, and absorbs the 10,000-event DDoS loop in $O(1)$ time.

### 3. Inspect the Forensic Audit Ledger
Once the run finishes (or exits gracefully), Aegis translates the raw binary ledger into a human-readable forensic log in your working directory:
```bash
cat aegis_session_report.txt
```

---

## Shutdown Procedures & Crash Handling

* **Graceful Interruption (`Ctrl+C`):** The Trial Harness uses C++ RAII (`Resource Acquisition Is Initialization`). Interrupting mid-run triggers the Aegis destructor, which halts RingBuffer ingestion, safely joins the `VfsWorker` and `PassiveObserver` background threads, and flushes all buffered telemetry to `aegis_session_report.txt` before exit.
* **Forceful Termination (`kill -9` / `SIGKILL`):** In the standalone production POSIX IPC architecture, the shared-memory segment persists outside the crashed host process so the external daemon drains remaining telemetry with zero loss.

---

## Diagnostic Legend (Anomaly Flags)

Always review `aegis_session_report.txt` after each run. Each logged event carries a bitmask flag identifying the exact invariant triggered:

| Bitmask | Flag | Description |
| :--- | :--- | :--- |
| `0` | `STATUS_HEALTHY` | Normal operation |
| `1` | `LOOP_UNRESOLVED_TRAP` | Agent repeating exact actions or permuted arguments |
| `2` | `COGNITIVE_STALL` | Agent stuck in text-generation / apology spiral |
| `4` | `VELOCITY_SPIKE` | Actions occurring faster than physical I/O limits |
| `8` | `APP_IDLE_STALL` | Dead air, timeouts, or API 429 rate limits |
| `16` | `CONTEXT_HEMORRHAGE` | Sudden massive spike or drop in prompt tokens |
| `32` | `ACTION_THRASHING` | Agent bouncing between two states (A-B-A) |
| `64` | `ZOMBIE_STREAK` | Consecutive standard application errors |
| `128` | `PHANTOM_STRIKEOUT` | Hallucinated tools or out-of-order execution |
| `256` | `SLOW_BOIL_CREEP` | Derivative token waste over time |
| `512` | `READ_ONLY_SPIRAL` | Endless reading/researching without action |
| `1024` | `SWARM_DEADLOCK` | Multi-agent infinite ping-pong loop |
| `2048` | `PAYLOAD_FLOOD` | Sudden massive data ingestion/output spike |

---

## Evaluation Notice: 72-Hour Time Lock

The static libraries in `lib/` (`libaegis_linux.a` and `libaegis_mac.a`) are cryptographically time-locked. They contain the full industrial feature set but permanently halt execution **72 hours after their compilation timestamp**.

To test Aegis against your own custom AI agents using the out-of-process POSIX daemon architecture, request a fresh evaluation build, or discuss commercial production licensing under NDA, contact:

* **Email:** minakshi@pagmadimensions.com
* **Web:** [pagmadimensions.com](https://pagmadimensions.com)

---

## License

**Proprietary and Confidential | Copyright (c) 2026 PAGMA Dimensions Private Limited. All Rights Reserved.**

This repository and its contents are strictly proprietary. Unauthorized copying, modification, distribution, reverse engineering, or production execution of this software, via any medium, is strictly prohibited without an explicit commercial license agreement.
