# Quantitative Trading & Execution Platform

## Architecture Case Study

> **Scope and sanitization:** This document summarizes the architecture, concurrency approach, risk controls, and verification scope of a private R&D platform. Credentials, endpoint URLs, proprietary signal logic, strategy parameters, and instrument identifiers have been omitted or anonymized.

- **Project context:** Personal R&D
- **Role:** Architecture and implementation
- **Development timeline:** More than two years of iterative development
- **Source availability:** Private
- **Status:** Ongoing research and validation
- **Public evidence:** This architecture summary and simplified protocol illustrations
- **Non-goals of this document:** No profitability, live-performance, production-SLA, or numerical latency claim is made

## 1. Problem and Goal

Bursty WebSocket market data, analytical workloads, decision logic, and pre-trade risk controls can interfere with one another when they share a single execution path.

The main engineering risks addressed by the design are:

1. **Execution-loop interference:** CPU-heavy research, historical queries, or blocking network calls can delay market-data processing and decision cycles.
2. **Coupled strategy and risk logic:** Embedding exposure limits and position sizing inside individual strategies makes safety behavior harder to review and test consistently.
3. **State divergence:** Local balances and positions can diverge from venue-reported state after network failures, partial fills, restarts, or missed events.
4. **Historical data leakage:** A backtest can produce misleading results if it accesses information that would not have been available at the simulated decision time.

The platform therefore separates market-data ingestion, decision components, risk validation, execution routing, and research workloads. Its intended order-submission path passes candidates through structured validation before they reach the execution boundary.

Here, an **agent** means a specialist decision component—for example, a technical, flow, liquidity, or macro component. This case study does not claim an LLM-based multi-agent system.

## 2. Technology Overview

- **Runtime and orchestration:** Python 3.13, `asyncio`, `threading`, `multiprocessing`, `subprocess`, `ctypes`, and `mmap`
- **Market-data IPC:** Apache Arrow `RecordBatch` payloads with Windows pagefile-backed shared-memory rings
- **Historical and analytical storage:** Date-partitioned Apache Parquet and DuckDB
- **Relational records:** SQLite
- **Scientific computing:** NumPy, pandas, and SciPy
- **Venue connectivity:** `ccxt.async_support`, `aiohttp`, `websockets`, `httpx`, and `requests`
- **Service and observability tooling:** FastAPI, Uvicorn, Rich, and structured JSONL journals
- **Credential handling:** Windows DPAPI, with an authenticated-encryption fallback based on AES-GCM
- **Testing:** `pytest` and `pytest-asyncio`

Arrow is used as a serialization and columnar-data format. This document does **not** describe the complete IPC path as zero-copy: serialization and payload copies may still occur.

## 3. High-Level Architecture

```text
                         LIVE DATA AND EXECUTION PATH

 Venue market-data feeds
          |
          v
 +------------------------+          asynchronous persistence
 | Data ingestion /       | --------------------------------------+
 | warehouse process      |                                       |
 +------------------------+                                       v
          |                                            Date-partitioned Parquet
          | Arrow payloads and shared-memory rings                |
          v                                                       |
 +------------------------+                                       |
 | Specialist decision    |                                       |
 | components            |                                       |
 +------------------------+                                       |
          |                                                       |
          v                                                       |
 +------------------------+                                       |
 | Consensus and regime-  |                                       |
 | aware decision engine  |                                       |
 +------------------------+                                       |
          | OpportunityPackage + MarketContextPackage              |
          v                                                       |
 +------------------------+                                       |
 | Separate risk gate     |                                       |
 | - exposure checks      |                                       |
 | - sizing constraints   |                                       |
 | - drawdown controls    |                                       |
 +------------------------+                                       |
          | ValidationResult                                      |
          v                                                       |
 +------------------------+                                       |
 | Serialized execution   |                                       |
 | router and reconciler  |                                       |
 +------------------------+                                       |
          |                                                       |
          v                                                       |
 Venue order API and venue-reported balances/positions             |
                                                                    |
                         ISOLATED RESEARCH PATH                     |
                                                                    |
 +------------------------+       point-in-time historical queries  |
 | Research and backtest  | <---------------------------------------+
 | process                |
 | - pattern analysis     |
 | - walk-forward tests   |
 | - Monte Carlo analysis |
 +------------------------+
```

Research and backtesting run outside the latency-sensitive decision path. Separating these workloads reduces coupling, although it does not eliminate operating-system scheduling delays, network uncertainty, or all garbage-collection and serialization costs.

## 4. Key Engineering Decisions

### 4.1 Optimistic Shared-Memory Reads

**Decision:** Use fixed-size shared-memory slots with a single-writer sequence protocol rather than requiring readers to acquire a mutex held by the ingestor.

**Protocol:**

1. The writer changes the sequence value to an odd state before mutating a slot.
2. It writes the payload and publication metadata.
3. It publishes an even, completed sequence value.
4. A reader samples the sequence, copies the payload, and samples the sequence again.
5. An odd or changed sequence causes the reader to discard the candidate and retry.

**Trade-offs:**

- The writer does not wait for readers to release a shared mutex.
- Readers may retry repeatedly and can exhaust a bounded retry budget.
- Fixed-stride slots simplify memory management but constrain payload sizing.
- The mechanism is Windows-specific and requires careful lifecycle and shutdown handling.

This is **optimistic synchronization**, not a wait-free system. A reader is not guaranteed to complete within a fixed number of steps.

Correctness also depends on writer-side publication ordering, reader-side atomic operations, slot-lifetime rules, and payload validation. Header alignment alone is not sufficient to establish those guarantees.

### 4.2 Separate Pre-Trade Risk Validation

**Decision:** Keep risk validation downstream of candidate generation rather than implementing independent sizing and exposure rules inside every strategy component.

The risk boundary accepts structured inputs conceptually represented by:

```text
OpportunityPackage + MarketContextPackage -> ValidationResult
```

Depending on the candidate and current context, validation can apply:

- Tail-risk and confidence adjustments
- Volatility-adjusted fractional sizing
- Drawdown circuit breakers
- Exposure caps
- Minimum risk or notional constraints
- Approval, downsizing, or rejection

**Trade-off:** Structured validation adds serialization and interface overhead. In return, it reduces coupling between strategy development and risk-policy implementation and gives those policies a narrower testing surface.

A software risk gate is not an absolute guarantee against implementation defects, invalid inputs, or execution paths outside the intended boundary. Testing and operational controls remain necessary.

### 4.3 Process and Thread Isolation

**Decision:** Move CPU-heavy research, pattern analysis, and backtesting into separate OS processes. Offload suitable blocking calls with worker threads rather than running them directly on the main asynchronous loop.

**Benefits:**

- Separate Python processes can execute CPU-heavy work without competing for the same interpreter’s GIL.
- A historical query is less likely to stall live decision processing.
- Component failures can be supervised and restarted with clearer boundaries.

**Costs:**

- More inter-process orchestration
- Health checks and shutdown coordination
- Serialization overhead
- More complex failure diagnosis

Process isolation reduces interference; it does not make the overall system deterministic or immune to resource exhaustion.

### 4.4 Historical Storage and Point-in-Time Queries

**Decision:** Buffer live observations and persist them asynchronously to date-partitioned Parquet files. Keep historical research outside the live execution loop.

DuckDB is treated as an **embedded analytical and catalog component**, not as a multi-writer database service. Analytical queries use separate read-only connections where appropriate, and the design does not assume that multiple catalog writers are safe.

`read_only=True` is not, by itself, a universal solution to concurrent database-file access. Catalog update and reader coordination must follow DuckDB’s actual process and concurrency constraints.

Likewise, immutable or partitioned Parquet files do **not** automatically prevent look-ahead bias. The research layer must apply explicit point-in-time boundaries based on when data occurred and when it became available to the strategy.

**Trade-off:** Hot data can be served through shared memory before asynchronous persistence catches up, but newly arrived observations may not immediately appear in historical storage.

## 5. Verification and Reliability

### Automated Test Scope

The private codebase contains **129 automated tests** covering areas including:

| Area | Examples of covered behavior |
|---|---|
| Decision logic | Consensus calculations, regime enum integrity, and freshness decay |
| Risk controls | Sizing behavior, constraint handling, and circuit-breaker triggers |
| Storage integration | DuckDB lock-handling behavior |
| Execution boundary | Isolated exchange-router contracts |

The test count describes suite size, not completeness. The public repository does not include the suite, a CI run, or a sanitized test report, so readers cannot independently reproduce those results here. Component tests also do not prove correctness under every concurrency, network, or venue failure.

### Decision Journals and Telemetry

Evaluation cycles produce separate JSONL records such as:

- `DECISION_EVALUATED`
- `CYCLE_OUTCOME`

These records capture decision inputs, active vetoes, risk verdicts, and reconciliation information. The two records are **not one atomic transaction**.

Queued analytical or observability writes may be discarded when their worker is saturated. That sink is therefore **best-effort telemetry**, not an authoritative record of order state. It must not be treated as a crash-safe, transactional audit guarantee across JSONL, SQLite, DuckDB, and the venue.

### Execution Routing

The execution router uses an `asyncio.Lock` to serialize venue calls within its process. This reduces self-inflicted request bursts but cannot guarantee rate-limit compliance across unrelated processes or external clients.

Transient network failures use bounded retry behavior with backoff and jitter where appropriate. Non-retryable venue errors are surfaced rather than repeatedly submitted blindly.

### Venue-State Reconciliation

Rather than relying exclusively on optimistic local position updates, the design reconciles balances and positions against venue-reported state:

- During startup
- After relevant order activity
- At periodic intervals

Reconciliation helps detect and correct local drift. It does not eliminate uncertainty: a network failure can still leave an order’s status unknown until subsequent venue queries or recovery logic resolve it.

### Credential and Environment Controls

Credentials are omitted from this repository. The private implementation uses current-user Windows DPAPI protection for supported deployment environments and an authenticated-encryption fallback. Production-capable execution paths are gated by explicit environment configuration.

These measures protect specific credential-handling paths; they are not a complete operational-security program.

## 6. Simplified Reader Protocol Illustration

The following example illustrates **control flow only**. The callbacks are abstractions; this function does not itself implement cross-process atomics, memory ordering, slot validation, or a complete shared-memory protocol.

```python
from collections.abc import Callable


class SeqlockRetryExhaustedError(RuntimeError):
    """The reader could not obtain a stable sequence within its retry budget."""


def optimistic_read(
    read_sequence: Callable[[], int],
    copy_payload: Callable[[], bytes],
    max_attempts: int = 10_000,
) -> bytes | None:
    """
    Return a candidate payload only if the sequence remains stable.

    None means that the writer has not initialized the slot.
    Retry exhaustion indicates continued contention, not proven corruption.
    """
    for _ in range(max_attempts):
        sequence_before = read_sequence()

        if sequence_before == 0:
            return None

        if sequence_before & 1:
            continue

        candidate = copy_payload()
        sequence_after = read_sequence()

        if sequence_before == sequence_after:
            return candidate

    raise SeqlockRetryExhaustedError(
        f"No stable sequence after {max_attempts} read attempts."
    )
```

A production implementation must additionally establish:

- Exactly one writer for each sequence-controlled region
- Correct atomic sequence operations and publication ordering
- Safe behavior during initialization, shutdown, and writer failure
- Bounded payload lengths and validation before deserialization
- A defined policy for retry exhaustion and stale data

The snippet should therefore be read as documentation of the retry pattern, not as proof that the private synchronization implementation is formally correct.

## 7. Current Limitations and Documentation Milestones

- No public latency benchmark is included, so this case study makes no sub-millisecond or high-frequency-trading latency claim.
- No live-trading performance or profitability claim is made.
- Public readers cannot currently reproduce the private test suite.
- Best-effort telemetry must remain clearly separated from authoritative order and position state.
- Point-in-time backtest correctness depends on query semantics and data-availability timestamps, not merely immutable files.
- Network and venue failures can leave execution state temporarily uncertain.

Useful future public artifacts would include a sanitized test matrix, benchmark methodology, and failure-injection scenarios that do not expose proprietary strategy behavior.
````
