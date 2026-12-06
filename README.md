# High-Precision Fixed-Income Bond Pricing Engine

Containerized Python 3.13 + FastAPI valuation microservice built for the **YUBI Engineering Challenge (Problem 1)**. It models deterministic fixed-rate bullet bonds across standard day-count bases, computes analytical & bump-reprice risk sensitivities, values instruments against interpolated zero curves, quantifies demand elasticity, and stores saved bond definitions in SQLite.

---

## Quickstart: Single-Command Container Run

On any clean Linux, macOS, or Windows machine with **Docker** and **GNU `make`**, you can build and run the complete verification showcase without creating a virtual environment or installing Python libraries on the host:

```bash
make run
```

> Without `make`, run the same two commands directly:
> `docker build -t yubi-bond-pricing-engine:local . && docker run --rm --network=none yubi-bond-pricing-engine:local python scripts/demo.py`
> (`make demo` is an alias for `make run`.)

### Inside `make run`
1. Builds an immutable `python:3.13-slim@sha256:...` image installing hash-verified runtime packages from [requirements.lock.txt](requirements.lock.txt) (`--require-hashes`).
2. Executes [scripts/demo.py](scripts/demo.py) offline inside `--network=none` (zero internet reliance, zero host port collisions) across 7 automated checks under 180 seconds:
   - **Multi-Convention & Out-of-Sample Valuation:** Values fixed benchmarks (`ACT_365`, `THIRTY_360` par, `ACT_ACT`, `THIRTY_E_360` with `LONG_FINAL` stub) alongside **5 seeded random out-of-sample bonds** (`seed=20261206`).
   - **Yield Round-Trip Proof:** Re-prices solved YTMs (`price -> yield -> price`) across all 9 bonds (`max |P_reprice - P_dirty| = 0`).
   - **Analytical vs. Numerical Risk:** Reports Macaulay/modified duration, convexity, and central DV01 checked against exact 1bp bumps.
   - **Demand Elasticity Model:** Evaluates $Q = Q_0 (P / P_0)^{-e}$ anchored explicitly to clean bond price.
   - **Zero-Curve & Parallel Shock Stress:** Prices over an interpolated curve (`+50 bps` credit spread), validates no-arbitrage discount factors in `(0, 1]`, solves implied `effectiveYield`, and runs `-100` to `+100 bps` shocks.
   - **Invariant & API Health Checks:** Asserts par equivalence, price-yield monotonicity, 8-worker thread determinism, and FastAPI `HTTP 200` responses across `/api/v1/health` + 5 valuation/risk endpoints.
   - **Portfolio Tick Throughput:** Runs the 96-bond market-tick reprice microbenchmark and prints `ALL CHECKS PASSED`.

---

## Starting the HTTP Service & Interactive Docs

### Via Docker
```bash
docker build -t yubi-bond-pricing-engine:local .
docker run --rm -d -p 8000:8000 --name yubi-bond-api yubi-bond-pricing-engine:local
```
- Browse interactive Swagger docs and test payloads live at **`http://127.0.0.1:8000/docs`**
- Readiness probe: **`GET http://127.0.0.1:8000/api/v1/health`**
- Stop container: **`docker rm -f yubi-bond-api`**

### Via Local Python 3.13 Virtual Environment
**Windows (PowerShell):**
```powershell
py -3.13 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --app-dir src --reload --port 8000
```
**Linux / macOS:**
```bash
python3.13 -m venv venv
source venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --app-dir src --reload --port 8000
```

---

## API Reference (`camelCase` JSON)

Invalid schemas return `HTTP 422`; domain errors (`yield <= -1`, `NaN`/`inf`, unsorted curves, non-convergent YTM, exponent overflow) return `HTTP 400`.

| Route | Parameters / Payload | Purpose |
| :--- | :--- | :--- |
| `GET /` | — | Service metadata and navigation links |
| `GET /api/v1/health` | — | Container liveness & readiness JSON |
| `POST /api/v1/bonds/price` | `?yield=0.05` + `BondInput` | Quantized dirty present value (`Decimal`, 6 dp) |
| `POST /api/v1/bonds/ytm` | `?targetPrice=101.21` + `BondInput` | Safeguarded Newton-Raphson / bisection YTM solver |
| `POST /api/v1/bonds/valuation` | `?marketYield=0.05` + `BondInput` | Dirty price, clean price, and accrued interest |
| `POST /api/v1/bonds/cash-flows` | `BondInput` | Dated coupon & principal schedule (`SHORT_FINAL` / `LONG_FINAL`) |
| `POST /api/v1/bonds/risk` | `?marketYield=0.05` + `BondInput` | Valuation plus Macaulay, modified duration, convexity, and DV01 |
| `POST /api/v1/bonds/curve-valuation` | `CurveValuationInput` | Interpolated zero-curve price, spread, discount factors, implied YTM |
| `POST /api/v1/bonds/scenarios` | `ScenarioInput` | Shocked dirty price, delta, and 2nd-order Taylor approximation |
| `POST /api/v1/bonds/demand` | `DemandInput` | Constant-elasticity demand estimate |
| `POST /api/v1/bonds/valuation-demand` | `ValuationDemandInput` | Joint clean-price valuation and demand elasticity output |
| `GET /api/v1/portfolio/bonds` | — | Fetch all saved bonds from SQLite (`data/yubi.db`) |
| `POST /api/v1/portfolio/bonds` | `SavedBondCreate` | Persist a named bond specification (`HTTP 201`) |
| `DELETE /api/v1/portfolio/bonds/{bond_id}` | Path `bond_id` (`int`) | Remove saved bond (`HTTP 204` / `404`) |

<details>
<summary>Sample <code>curl</code> calls for valuation and curve pricing</summary>

```bash
curl -X POST "http://127.0.0.1:8000/api/v1/bonds/valuation?marketYield=0.05" \
  -H "Content-Type: application/json" \
  -d '{"faceValue":100,"couponRate":0.05,"issueDate":"2023-01-01","maturityDate":"2024-01-01","settlementDate":"2023-04-01","frequency":"ANNUAL","dayCountConvention":"ACT_365"}'

curl -X POST "http://127.0.0.1:8000/api/v1/bonds/curve-valuation" \
  -H "Content-Type: application/json" \
  -d '{"bond":{"faceValue":1000,"couponRate":0.06,"issueDate":"2023-01-01","maturityDate":"2028-01-01","settlementDate":"2023-01-01","frequency":"ANNUAL","dayCountConvention":"THIRTY_360"},"curve":[{"maturityYears":1.0,"zeroRate":0.035},{"maturityYears":5.0,"zeroRate":0.044},{"maturityYears":10.0,"zeroRate":0.048}],"creditSpread":0.005}'
```

</details>

---

## Quantitative Rules & Design Scope

- **Schedules & Accrual:** Supports `ANNUAL`, `SEMI_ANNUAL`, and `QUARTERLY` coupons with month-end anchoring and `SHORT_FINAL` / `LONG_FINAL` stub proration.
- **Day-Count Conventions:** `ACT_360`, `ACT_365`, `ACT_365F`, year-split `ACT_ACT`, `THIRTY_360` (US), and `THIRTY_E_360` (European).
- **Compounding & Precision:** Accumulates cash-flow values in 20-digit `Decimal` (`ROUND_HALF_EVEN`) under annual effective discounting $(1 + y)^{-t}$.
- **Explicit Scope Boundary:** Dates follow unadjusted calendar schedules; holiday calendars (`FOLLOWING`, `MODIFIED_FOLLOWING`, `PRECEDING`) are omitted by design and outlined in [docs/DEFENSE.md](docs/DEFENSE.md).

---

## Test Suite, Quality Gates & Benchmarks

With `venv` activated:
- **`make test`** — `94` tests across unit, Java-reference parity, QuantLib `1.44` differential parity, Hypothesis property checks, concurrency determinism, and `400`/`422` validation.
- **`make test-full`** — `10,000`-example Hypothesis fuzzing profile (`YUBI_HYPOTHESIS_PROFILE=full`).
- **`make stability`** — `10` back-to-back `pytest` runs via [scripts/check_stability.py](scripts/check_stability.py).
- **`make lint` / `make typecheck`** — `ruff` clean & `mypy --strict` (`0` errors across `9` source files).
- **`make benchmark`** — Statistical latency/throughput comparison against [benchmarks/baseline.json](benchmarks/baseline.json).
- **`make evaluate`** — Full weighted 4-pillar audit (`35/25/20/20`) emitting `scorecard.json`.

*(Standalone checks: `scripts/check_structure.py`, `scripts/check_dependencies.py`, `scripts/check_hardcoding.py`, and `scripts/check_submission.py`. Mutation tool `mutmut` requires POSIX `fork()`/`resource` and is skipped on Windows in favor of directional perturbation tests.)*

---

## Project Structure

```text
src/app/               FastAPI endpoints, schemas, day-count math, pricing, analytics, SQLite ORM
tests/                 94 automated tests (parity, conventions, QuantLib, Hypothesis, concurrency)
scripts/               Offline Docker verification runner, stability checker, static gates, scorecard
benchmarks/            p50/p95/p99 statistical benchmark harness + regression baseline
docs/DEFENSE.md        Architecture overview, constraint-change drills, 5-minute defense script
Dockerfile             Digest-pinned Python 3.13 container using --require-hashes lockfile
requirements*.txt      Pinned dev, runtime, and Linux SHA-256 lock files
SUBMISSION.md          Concise 8-part technical submission write-up (<= 800 words)
```
