# Problem 1 - High-Precision Bond Pricing Engine

**Submission Header:** Problem 1 - High-Precision Bond Pricing Engine  
**Candidate Name:** Satyanarayana Karthikeya Kuna  
**Institution & Roll Identifier:** Vellore Institute of Technology | 23BAI1178  
**GitHub Repository Link:** https://github.com/KarthikeyaKuna/YUBI-High-Precision-Bond-Pricing.git  
**Target Commit Hash:** b185d789bd066c00db11548a01110052743ed7b2

## 1. Problem Definition

Institutional fixed-income valuation demands exact, repeatable pricing across heterogeneous day-count conventions, coupon frequencies, stub periods, and yield curves. Small floating-point drift, convention ambiguities, or non-monotone sensitivities violate core pricing invariants. This project delivers a deterministic, containerized Python 3.13 bond engine covering flat-yield valuation, YTM root-finding, duration/convexity/DV01, zero-curve discounting, rate shocks, demand elasticity, and SQLite portfolio persistence.

## 2. Solution Approach with Use Case

From a clean checkout, `make run` builds an offline, hash-locked Linux Docker container and runs `scripts/demo.py` (`--network=none`) through fixed multi-convention samples, stub bonds, 5 seeded random out-of-sample bonds, YTM round-trips, bump-and-reprice DV01 cross-checks, demand elasticity, curve scenarios, core invariants, and a 96-bond tick reprice benchmark in under a second of compute time. Analyst flow via HTTP: (1) submit `BondInput` with yield, zero curve, or bps shock list; (2) validate ingress rules and build unadjusted schedules once per request (end-of-month retention + `SHORT_FINAL`/`LONG_FINAL` stubs); (3) return dirty/clean prices, accrued interest, risk sensitivities, or curve discount factors; (4) pair clean valuation with constant-elasticity demand $Q = Q_0 (P/P_0)^{-e}$ or save bond specs to SQLite. Trade-off: deterministic cash-flow iteration in `Decimal` was prioritized over vectorized float shortcuts for exact financial auditability.

## 3. User Interface Design

Serving the FastAPI app via Docker (`docker run -p 8000:8000 ...`) exposes an interactive OpenAPI/Swagger portal at `/docs` alongside `/` and `/api/v1/health` so reviewers can search and execute all 14 routes directly in a browser: valuation (`/bonds/{price,ytm,valuation,cash-flows}`), risk & curve stress (`/bonds/{risk,curve-valuation,scenarios}`), demand (`/bonds/{demand,valuation-demand}`), and persistence (`/portfolio/bonds`). Schemas use `camelCase` JSON and configurable CORS.

## 4. System Architecture & Technical Approach

`schemas.py` validates contractual dates (`issue <= settlement <= maturity`), bounds, and strictly increasing curve tenors via Pydantic v2. `day_count.py` computes unadjusted year fractions for `ACT_360`, `ACT_365`, `ACT_365F`, leap-split `ACT_ACT`, US `THIRTY_360`, and Eurobond `THIRTY_E_360` (holiday calendars are an intentional scope exclusion). `pricing.py` builds schedules, accumulates present values in 20-digit `Decimal` (`ROUND_HALF_EVEN`) paired with finite `float` annual-effective discounting $(1+y)^{-t}$, solves YTM with safeguarded Newton-Raphson + bisection (`1e-13` tolerance), and evaluates demand elasticity. `analytics.py` derives Macaulay/modified duration, convexity, central/forward DV01, and zero-curve valuations with implied equivalent YTM. `main.py` reuses schedules within each request and checks cleanly under `mypy --strict`.

## 5. Invariants, Concurrency & Edge Conditions

Malformed dates, non-positive face values, coupon rates outside `[0,1]`, `NaN`/`inf` or `<= -1` yields/spreads, duplicate curve tenors, and `OverflowError` exponents fail deterministically with HTTP `422` or `400`. Verified invariants include `clean + accrued == dirty`, zero accrued on exact coupon dates, strictly valid no-arbitrage discount factors in `(0, 1]` for non-negative rates, YTM round-trip residuals `<= 1e-10`, and byte-identical JSON across separate OS processes and 1/4/16-worker thread pools. Across `94` automated tests (`95.38%` branch coverage; `pricing.py`: `93%`, `analytics.py`: `95%`), core results also match QuantLib `1.44` differential benchmarks and Hypothesis property tests.

## 6. Empirical Benchmarks & Performance Metrics

Measured after final pruning on Windows Python 3.13.3 (`benchmarks/benchmark.py`, 5 warm-ups, 30 repetitions, quarterly `ACT_365F` bond):

- `1Y_price`: p50 `4.22 us`, p95 `5.19 us`, p99 `5.93 us`, CI95 `+/-0.17 us`, `229,432 ops/s`, peak `0.85 KiB` (naive baseline p50 `10.48 us`)
- `10Y_price`: p50 `35.00 us`, p99 `39.70 us`, `28,284 ops/s` (naive `75.72 us`); `10Y_ytm`: p50 `196.94 us`
- `30Y_price`: p50 `105.40 us`, p99 `135.90 us`, `9,328 ops/s` (naive `224.61 us`); `30Y_ytm`: p50 `626.58 us`
- Batch throughput (`1Y_price`): `1k` in `4.18 ms` p50 (`235,881 ops/s`), `100k` in `1049.68 ms` p50 (`96,657 ops/s`)
- 96-bond market-tick curve reprice: p50 `12.58 ms` (`7,637 ops/s`), `deterministic=True`

## 7. Trade-Off Analysis & Scalability Limits

Evaluating individual payment schedules is `O(n)` in cash flows—fast enough for single-bond API latency while guaranteeing exact `Decimal` audit trails, though throughput drops linearly for long 30-year quarterly portfolios. At 10x scale, separating bulk batch endpoints onto NumPy matrix discounting, caching interpolated curve knots per market tick, dispatching heavy runs to worker queues, and replacing SQLite with pooled PostgreSQL removes per-request and single-writer bottlenecks.

## 8. AI Assistance Audit Log

AI coding assistants (Codex and Antigravity) supported initial scaffolding, test authoring, and evaluation tooling. During testing, FastAPI `0.165.1` failed under OpenTelemetry instrumentation and was pinned to `0.115.12` via hash-locked `requirements.lock.txt`. Independent invariant reviews also exposed three critical bugs—inverted zero-curve discount factors returning $(1+r)^t$ instead of $(1+r)^{-t}$, an unweighted curve-knot mean masquerading as `effective_yield`, and unhandled `OverflowError` in power calculations—each resolved and permanently guarded in `pytest`.
