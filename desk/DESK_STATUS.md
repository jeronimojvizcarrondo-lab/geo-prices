# DESK STATUS — v6 Actions, code-rendered, no model

- v6 Actions 2026-12-12T00:18:56Z — status: DEGRADED: price file is stale (14.4 h old)
- Price file age: 14.4 hours (generated 2026-12-11T09:53:33Z, read from raw-url) — STALE: it predates the last scheduled update.
- API spend this month so far: $0.00 (hard limit $92, today $0.00).
- Source health: 181 ok / 45 missing / 42 swapped; 1 skipped (key not set).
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
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) Hormuz war A: na
- oil short: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) Hormuz war B: na
- tankers long: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) Shadow-fleet sanctions B: na
- copper long: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) Chile copper labour B: na
- corn long: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) US harvest / grains B: na
- wheat long: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
  - (b) Black Sea / Ukraine B: na
- gold long: (a) none in window
  - (f) gate_inputs.json written 912 h ago (> 24 h)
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
| oil short | Hormuz war B | BZ=F close <100 | BZ=F < 100 | 84.11 | not evaluable | bridge missing or stale |
| tankers long | Shadow-fleet sanctions B | = bridge FRO trend UP + DIP_ZONE | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| tankers long | Shadow-fleet sanctions B | a UKMTO warning number quoted by two outlets ≤72h — E7 ; today trend FLAT = not met | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | = a company IR page or Sernageomin notice, dated after 16 Oct and ≤72h old, containing one mine name | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | the word strike, huelga or paralización | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| copper long | Chile copper labour B | bridge HG=F DIP_ZONE with trend UP | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| corn long | US harvest / grains B | NASS Crop Progress corn harvested ≥5 pts behind the 5-yr average | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| corn long | US harvest / grains B | ZC=F close >500 | ZC=F > 500 | 447.25 | not evaluable | bridge missing or stale |
| wheat long | Black Sea / Ukraine B | port outage or Azov closure confirmed Tier 1 | - | - | not evaluable | needs documents / counts / polls / other data the job cannot read |
| wheat long | Black Sea / Ukraine B | ZW=F close >690 | ZW=F > 690 | 564.5 | not evaluable | bridge missing or stale |
| gold long | Fed / real yields A | = a treasury.gov/FRED DFII10 print ≤2.70 dated on or before 4 Nov | DFII10 ≤ 2.70 | 2.64 | not evaluable | DFII10 dated 2026-10-27: older than 7 days or missing |

## Bridge prices (asof = the bar date of the last price)

| symbol | last | 1d % | trend | dip_zone | asof |
|---|---|---|---|---|---|
| BZ=F | 84.11 | -6.73 | DOWN | False | 2026-12-11 |
| FRO | 47.84 | -1.83 | DOWN | True | 2026-12-10 |
| HG=F | 5.5 | 0.46 | DOWN | False | 2026-12-11 |
| ZC=F | 447.25 | 3.59 | FLAT | False | 2026-12-11 |
| ZW=F | 564.5 | 4.34 | DOWN | False | 2026-12-11 |
| GC=F | 3748.5 | 0.07 | DOWN | True | 2026-12-11 |
| SI=F | 43.9 | -0.01 | DOWN | True | 2026-12-11 |
| NG=F | 4.037 | 1.59 | UP | False | 2026-12-11 |
| EWZ | 30.16 | -3.27 | DOWN | False | 2026-12-10 |
| SPY | 703.5 | -2.93 | DOWN | False | 2026-12-10 |
| BNO | 58.76 | -0.19 | DOWN | True | 2026-12-10 |
| SCO | 20.68 | 0.29 | UP | True | 2026-12-10 |
| GLD | 338.14 | -4.13 | DOWN | False | 2026-12-10 |
| CPER | 32.74 | -3.05 | DOWN | False | 2026-12-10 |
| COPX | 60.74 | -5.76 | DOWN | False | 2026-12-10 |
| CORN | 16.91 | -1.74 | DOWN | False | 2026-12-10 |
| WEAT | 20.63 | 0.1 | DOWN | False | 2026-12-10 |
| UNG | 11.31 | 9.17 | UP | False | 2026-12-10 |
| SLV | 39.27 | -7.62 | DOWN | False | 2026-12-10 |

Real-yield data (FRED) newest date: 2026-10-27; stale: True.
Gate legs not evaluable: fed real-yield leg.
