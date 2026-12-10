## José Antonio López Reyes

**Linux Systems & Performance Engineer** · Monterrey, Mexico

I work on the parts of a system where correctness and performance meet: concurrent C11/POSIX userspace code, transactional state on SQLite WAL, crash recovery, and the measurement discipline needed to tell a real improvement from noise. My public work is documented as evidence, with its limits stated next to its results.

---

### Engineering focus

- **Concurrent transactional execution** — single-writer pipelines, bounded queues, backpressure, lease/fencing authority, and per-operation acknowledgement reconciliation.
- **Failure behaviour** — what a system guarantees after an abrupt process kill, an ambiguous `COMMIT`, a stolen lease, or resource exhaustion, and how that is checked independently.
- **Performance analysis** — paired experimental designs, workload-specific claims, latency/throughput trade-offs, and disclosure of regressions alongside gains.
- **Linux/Unix userspace on ARM64** — native builds under strict warnings and sanitizers, running on constrained, thermally variable hardware.

---

### Featured case study — KSR2

**[ksr2-benchmark-study](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study)** · public engineering evidence study · C11/POSIX · SQLite WAL · ARM64 Linux/Android userspace

KSR2 studies a native C11/POSIX transactional execution engine built on SQLite WAL: one WAL writer fed by bounded FIFO rings, authority fencing, and per-operation acknowledgement reconciliation. The study compares a redesigned pipeline (`v1.1-C`) against a re-executed frozen baseline (`v1.0`) and reports both where it wins and where it loses.

I directed the systems architecture, execution contracts, experimental methodology, technical diagnosis, and interpretation of results, and guided and reviewed the AI-assisted implementation. The repository publishes aggregated results and documentation; the implementation source and raw per-block evidence remain proprietary.

#### Principal experimental outcomes

| Result | Value | Scope and qualification |
|---|---|---|
| Confirmatory throughput | **+56.3%** median integral throughput (`1.563x`) | Single pre-specified hypothesis: E1 `main/w8`, `batch=256`, N=7 paired blocks; 6/7 directional, IQR `1.366x–1.688x`. Specific to this workload and device — not a general performance claim. |
| Statistical test | exact paired sign-permutation **p = 0.03125** | Two-sided, n=7. All other comparisons are reported as exploratory, without confirmatory p-values. |
| Experimental volume | **3,259,000** measured operations · **228** reported experimental blocks | Plus **54,000** equivalence-control operations, counted separately and never mixed into measured replicas. |
| Native test suite | **187/187** reported tests passing | Also run under ASan+UBSan. TSan was unusable in the tested environment; no race-freedom claim is made. |
| Trace precedence | **467,711** real-time precedence relationships evaluated, 0 violations | Empirical trace validation (published aggregate), not formal verification. |
| Crash recovery | **7/7** reported `SIGKILL` recovery scenarios passed | External process interruption only — not electrical power-loss or reboot durability. |

The same study documents a measured **regression**: in the `durability` profile (`batch=1`) the redesigned pipeline is slower than the baseline, and the report explains the mechanism. VFS write accounting counts SQLite `xWrite`/`xSync` calls, not physical NAND writes. Results come from one device and have not been independently replicated; completion of a final independent adversarial source-code review is not claimed.

**Read the evidence:**
[Technical report](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/TECHNICAL_REPORT.md) ·
[Methodology](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/METHODOLOGY.md) ·
[Architecture](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/ARCHITECTURE.md) ·
[Optimization report](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/OPTIMIZATION_REPORT.md) ·
[Limitations](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/LIMITATIONS.md) ·
[Aggregated results](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/tree/main/results)

---

### Technical competencies

| Area | Scope |
|---|---|
| Systems programming | C11, POSIX threads and processes, signals, file descriptors, strict `-Wall -Wextra -Werror` builds |
| Linux/Unix userspace | ARM64 Linux/Android userspace, process supervision, resource and thermal constraints |
| Concurrency | Single-writer designs, bounded FIFO/SPSC rings, backpressure, cancellation and drain semantics |
| Transactional reliability | SQLite WAL, checkpoints and reader pinning, idempotency, lease/fencing tokens, ambiguous-commit reconciliation |
| Failure diagnosis | Crash-recovery scenarios, fault-mutation negative cases, sanitizer triage (ASan, UBSan), invariant checking |
| Performance engineering | Paired A/B design, exact permutation inference, latency percentiles, Pareto trade-offs, open-loop load without coordinated omission |
| Automation | Python verification and experiment orchestration, Git-based review workflows |

---

### Engineering methodology

1. **Define the contract before the code.** State what must hold after success, failure, and interruption, then check it with a verifier that does not share the implementation's assumptions.
2. **Pre-register the claim.** One confirmatory hypothesis, paired measurements, an exact test; everything else is labelled exploratory.
3. **Report regressions with their mechanism.** A trade-off that is explained is more useful to a team than a headline number.
4. **Name the boundary of every result.** Process kill is not power loss; VFS calls are not NAND writes; trace validation is not proof.
5. **Fail closed.** Measurements taken outside admitted conditions are discarded and re-run, not adjusted.

---

### Opportunities

Open to **international remote roles**, full-time or **B2B contract**, in:

Linux systems engineering · systems performance engineering · reliability engineering · transactional systems · infrastructure automation · production support

The best way to evaluate my work is the [KSR2 technical report](https://github.com/antoniolopezxxd-netizen/ksr2-benchmark-study/blob/main/TECHNICAL_REPORT.md).
