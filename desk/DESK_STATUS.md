# DESK STATUS — v6 Actions, code-rendered, no model

- v6 Actions 2026-12-03T08:49:54Z — status: DEGRADED: price file is stale (17.0 h old)
- Price file age: 17.0 hours (generated 2026-12-02T15:49:14Z, read from raw-url) — STALE: it predates the last scheduled update.
- API spend this month so far: $0.00 (hard limit $92, today $0.00).
- Source health: 183 ok / 43 missing / 39 swapped; 1 skipped (key not set).
- Book 1: n=0 open=0 · mean R n/a · mean twin_R n/a · diff n/a · bootstrap 90% lower bound of diff n/a (10,000 resamples, seed 7) · max drawdown 0.00R · logged-before-fill 0/0 · open marks Σ +0.00R  //  Book 2: n=7 open=0 · mean R +0.33 · mean twin_R -0.01 · diff +0.34 · bootstrap 90% lower bound of diff -0.37 (10,000 resamples, seed 7) · max drawdown 2.04R · logged-before-fill 3/7 · open marks Σ +0.00R

## Gate verdict by market

Legs (a) verified driver, (b) trigger, (f) desk-written opposing case are supplied by the runner (desk/numbers.py). `not evaluable` means the runner could not evaluate the leg; it is not a FAIL.

| market | dir | a | b | f | verdict |
|---|---|---|---|---|---|
| oil | long | fail | not evaluable | not evaluable | QUIET |
| oil | short | fail | not evaluable | not evaluable | QUIET |
| tankers | long | fail | not evaluable | not evaluable | QUIET |
| copper | long | fail | not evaluable | not evaluable | QUIET |
| corn | long | fail | not evaluable | not evaluable | QUIET |
| wheat | long | fail | not evaluable | not evaluable | QUIET |
| gold | long | fail | not evaluable | not evaluable | QUIET |

## Gate evidence

- oil long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Hormuz war A: na
- oil short: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Hormuz war B: na
- tankers long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Shadow-fleet sanctions B: na
- copper long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Chile copper labour B: na
- corn long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) US harvest / grains B: na
- wheat long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Black Sea / Ukraine B: na
- gold long: (a) none in window
  - (f) gate_inputs.json written 705 h ago (> 24 h)
  - (b) Fed / real yields A: na

## Gate (b) clauses

Clauses extracted from the claude/THREADS.md trigger of the ticket for each market/direction, split on AND. Any numeric clause false makes (b) fail; any non-numeric or unreadable clause makes it not evaluable.

| market dir | ticket | clause | evaluated | value | result | source |
|---|---|---|---|---|---|---|
| oil long | Hormuz war A | = sources.md row : 7d mean of the newest 7 n_total rows ≤ /day | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| oil long | Hormuz war A | a new UKMTO warning number quoted by two outlets ≤48h | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| oil long | Hormuz war A | bridge BZ=F DIP_ZONE with trend UP | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| oil short | Hormuz war B | PortWatch Hormuz 7d mean of n_total ≥ /day | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| oil short | Hormuz war B | no new UKMTO warning number for 7 days | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| oil short | Hormuz war B | BZ=F close <100 | BZ=F < 100 | 93.22 | not evaluable | bridge missing or stale |
| tankers long | Shadow-fleet sanctions B | = bridge FRO trend UP + DIP_ZONE | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| tankers long | Shadow-fleet sanctions B | a UKMTO warning number quoted by two outlets ≤72h — E7 ; today trend FLAT = not met | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | = a company IR page or Sernageomin notice, dated after 16 Oct and ≤72h old, containing one mine name | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | the word strike, huelga or paralización | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | bridge HG=F DIP_ZONE with trend UP | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| corn long | US harvest / grains B | NASS Crop Progress corn harvested ≥5 pts behind the 5-yr average | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| corn long | US harvest / grains B | ZC=F close >500 | ZC=F > 500 | 465.75 | not evaluable | bridge missing or stale |
| wheat long | Black Sea / Ukraine B | port outage or Azov closure confirmed Tier 1 | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| wheat long | Black Sea / Ukraine B | ZW=F close >690 | ZW=F > 690 | 597.5 | not evaluable | bridge missing or stale |
| gold long | Fed / real yields A | = a treasury.gov/FRED DFII10 print ≤2.70 dated on or before 4 Nov | DFII10 ≤ 2.70 | 2.64 | not evaluable | DFII10 dated 2026-10-27: older than 7 days or missing |

## Bridge prices (asof = the bar date of the last price)

| symbol | last | 1d % | trend | dip_zone | asof |
|---|---|---|---|---|---|
| BZ=F | 93.22 | -1.66 | DOWN | True | 2026-12-02 |
| FRO | 48.94 | -0.97 | FLAT | False | 2026-12-02 |
| HG=F | 5.646 | 2.58 | DOWN | True | 2026-12-02 |
| ZC=F | 465.75 | 4.43 | FLAT | False | 2026-12-02 |
| ZW=F | 597.5 | 5.85 | FLAT | False | 2026-12-02 |
| GC=F | 3670.2 | 1.17 | DOWN | True | 2026-12-02 |
| SI=F | 44.43 | 3.81 | DOWN | False | 2026-12-02 |
| NG=F | 3.511 | 0.75 | UP | True | 2026-12-02 |
| EWZ | 32.41 | -0.61 | FLAT | False | 2026-12-02 |
| SPY | 738.4 | -0.09 | FLAT | False | 2026-12-02 |
| BNO | 62.79 | 1.34 | FLAT | False | 2026-12-02 |
| SCO | 18.92 | -2.48 | DOWN | False | 2026-12-02 |
| GLD | 334.02 | 1.03 | DOWN | True | 2026-12-02 |
| CPER | 33.54 | 1.19 | DOWN | True | 2026-12-02 |
| COPX | 63.63 | 0.52 | DOWN | False | 2026-12-02 |
| CORN | 17.59 | 1.04 | FLAT | False | 2026-12-02 |
| WEAT | 21.75 | 1.12 | DOWN | False | 2026-12-02 |
| UNG | 9.775 | -0.86 | DOWN | True | 2026-12-02 |
| SLV | 39.9 | 2.27 | DOWN | False | 2026-12-02 |

Real-yield data (FRED) newest date: 2026-10-27; stale: True.
Gate legs not evaluable: fed real-yield leg.
