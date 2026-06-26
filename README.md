# MILP Robustness Analysis — Maghreb Steel (B9)

A Monte Carlo robustness analysis of a Mixed-Integer Linear Program for steel production planning at Maghreb Steel (Casablanca). The study answers the question: **if real machine throughputs are uncertain by ±5%, does the optimal production plan remain feasible, and what safety margin should be provisioned?**

> Part of a larger Operations Research project — EMINES UM6P | June 2026  
> This script is my individual contribution to the group project [`maghrebSteel-G2`](link-to-main-repo)

---

## Context

Maghreb Steel's production network has 7 machines (PK, CRMA, CRMB, BAF, SKP, LGA, LGB) processing 4 steel families (CRC, HDG, PPGI, BACR) over a 4-week horizon. The base MILP optimizer computes an optimal production plan with a contribution margin of **45.69 M MAD** across 63 orders.

This script tests how robust that plan is when machine throughputs deviate from their nominal values — as they always do in real industrial conditions.

---

## Skills Demonstrated

- **Operations Research** — MILP formulation, Pyomo modeling, HiGHS solver
- **Stochastic analysis** — Monte Carlo simulation, uncertainty quantification
- **Statistics** — Pearson correlation, percentile analysis, distribution characterization
- **Python** — numpy, pandas, pyomo, openpyxl, matplotlib, object-oriented scripting
- **Industrial engineering** — production planning, bottleneck analysis, capacity management
- **Data export** — structured multi-sheet Excel reporting with automated interpretation

---

## Method

```
1. Solve the nominal MILP → baseline plan (reference margin)
2. Generate 50 random throughput scenarios: each machine gets an
   independent Uniform[−5%, +5%] factor (seed=42 for reproducibility)
3. For each scenario:
   a. Check feasibility of the frozen baseline plan (no re-optimization)
   b. Re-optimize the full MILP with the perturbed throughputs (2% MIP gap)
4. Compute robustness statistics and per-machine impact rankings
5. Export results to a 9-sheet Excel file
```

Two robustness measures are deliberately kept separate:
- **Financial robustness**: how much does the re-optimized margin vary?
- **Operational robustness**: can the frozen baseline plan be executed as-is?

---

## Key Results

| Indicator | Value |
|---|---|
| Baseline margin | 44.98 M MAD (2% gap baseline) |
| Mean re-optimized margin | 45.28 M MAD |
| Margin std dev | 231 K MAD |
| Minimum observed margin | 44.89 M MAD (−0.19%) |
| P10 (worst 10% of scenarios) | 44.99 M MAD |
| Safety margin needed | **None** — P10 > baseline |
| Baseline plan physically feasible | **12 / 50 runs (24%)** |

**Main finding:** the system is financially robust but physically rigid. Re-optimizing absorbs perturbations almost entirely. Executing the frozen plan without adjustment fails in 88% of scenarios.

**Most critical resource:** BAF (Pearson r = +0.538 with margin, ~44,000 MAD per +1% throughput). CRMB has the highest physical violation rate (56%) but near-zero economic impact — the optimizer reroutes around it.

**Most fragile orders:** CMD-060 (refused in 96% of scenarios), CMD-061 (88%).

---

## Output

A single Excel file with 9 sheets:

| Sheet | Content |
|---|---|
| `Résumé` | Global KPIs, safety margin, interpretation |
| `Détail_runs` | One row per simulation with all machine factors and refused orders |
| `Config_marge_MIN` | Exact configuration of the worst-margin run |
| `Config_marge_MAX` | Exact configuration of the best-margin run |
| `Impact_machines` | Pearson correlation + sensitivity (MAD/+1% throughput) per machine |
| `Violations_detail` | Every capacity violation across all 50 runs |
| `Commandes_fragiles` | Most frequently refused orders with full order profile |
| `Machines_critiques` | Violation frequency ranking with criticality level |
| `Distribution_percentiles` | Full margin distribution (P0 to P100) |

---

## Usage

### Requirements

```bash
pip install pyomo highspy pandas numpy openpyxl matplotlib
```

### Dependencies

This script requires two files from the main project:
- `data_loader1.py` — loads the Excel data file into a structured dict
- `model1.py` — builds the Pyomo MILP model

```bash
# Place in the same directory as data_loader1.py and model1.py
python robustesse_B9.py
```

The script will:
1. Solve the baseline MILP (~few minutes depending on hardware)
2. Run 50 Monte Carlo re-optimizations (~30–90 min total)
3. Output `robustesse_B9_YYYYMMDD_HHMMSS.xlsx`

### Parameters (top of script)

```python
N_SIMULATIONS    = 50      # number of Monte Carlo runs
INCERTITUDE      = 0.05    # ±5% throughput uncertainty
ACTIVER_B2       = True    # allow late deliveries with penalty
ACTIVER_B4       = True    # production campaign constraints
GRAINE_ALEATOIRE = 42      # random seed for reproducibility
```

---

## Project Structure

```
├── robustesse_B9.py          # this script
├── data_loader1.py           # from main project (required)
├── model1.py                 # from main project (required)
├── Donnees_MaghrebSteel.xlsx # input data (not included)
└── robustesse_B9_*.xlsx      # generated output
```

---

## Technical Notes

**Why 2% MIP gap for Monte Carlo runs?**
The base case uses a 0.004% gap (992s solve time). Running 50 such optimizations would take ~14 hours. At 2% gap, each run solves in 15–90 seconds, making the full study feasible in under 2 hours with acceptable accuracy for statistical analysis.

**Why separate physical and financial robustness?**
A plan can be financially robust (re-optimization recovers the margin) while physically fragile (the frozen plan violates capacity). Conflating the two gives misleading conclusions. This distinction is the core methodological contribution of the analysis.

**Why is CRMB fragile but not economically critical?**
CRMB has a 56% physical violation rate but r ≈ −0.06 correlation with margin. When CRMB throughput drops, the optimizer reroutes production via CRMA or shifts timing — the margin is preserved. BAF has no such alternative, which is why its throughput directly drives margin outcomes.

---

## Main Project

This script is part of a larger group project:  
→ [[`maghrebSteel-G2`](link-to-main-repo)](https://github.com/ikramelassam/Maghreebsteel_optimization.git) — full MILP optimizer + React/Flask interface

**My contributions to the main project:** mathematical formulation of the MILP model, parts of the backend (`model1.py`, `main.py`, `data_loader1.py`), and this robustness analysis in its entirety.

---

## Author

**Ikram El Assam** — EMINES UM6P, promotion 2028
