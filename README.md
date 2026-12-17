# RMRP-VF: instances, results and logs

Data supporting the paper "Persistent Multi-UAV Forest Surveillance for Wildfire Detection: Modelling, Optimisation, and a Case Study".

## Contents

| Folder | Content |
| --- | --- |
| `instances/benchmark` | 26 benchmark instances: 10 with 25 task nodes, 10 with 50 and 6 with 100 |
| `instances/sensitivity_objective_weights` | 50 instances: the ten 50-node instances under five alternative weight settings |
| `instances/sensitivity_hr_share_revisit_interval` | 12 instances: n50_inst1 to n50_inst3 with 10 or 30% HR nodes, as well as a revisit interval of 30 or 60 min |
| `instances/sensitivity_fleet_endurance` | 21 instances: n50_inst1 to n50_inst3 with other fleet sizes or endurance values |
| `instances/case_study` | Köyceğiz-Ula case instance, and five variants with other fleet sizes or endurance values |
| `results` | One CSV file per method and experiment, same folder names as above |
| `solutions` | One JSON file per reported solution, with the routes, same folder names as above |
| `logs` | Log files of the runs, same folder names as above |

The base setting of each sensitivity experiment is the corresponding benchmark instance.

## Instance files

All instances are JSON files. Distances are Euclidean, times are in minutes, and the first node is the depot.

Benchmark and sensitivity instances:

- `params`: endurance `B`, fleet size `V_max`, speed `v`, service time `s`, tolerance `epsilon`, sensor radius `R`, revisit intervals `delta_HR` and `delta_STD`, copy ceilings `K_comp_max_HR` and `K_comp_max_STD`, and the objective weights `omega1`, `omega2`, `omega3` (rho1, rho2, rho3 in the paper).
- `risk_classification`: spatial isolation scores and the list of high-risk nodes.
- `nodes`: identifier, coordinates `x`, `y`, class `type`, revisit interval `delta`, number of copies `K`, and coverage neighbourhood `Ni`.

Case-study instance:

- `parameters`: same quantities as above.
- `nodes`: identifier, name, zone, latitude and longitude, planar coordinates `x`, `y` in km, class `type`, Fire Risk Index `FRI` with its four component scores, and the distance to the nearest 2021 burnt-area perimeter.
- `distance_matrix`: distances in km.

## Result files

| File | Method |
| --- | --- |
| `matheuristic_results.csv` | Proposed matheuristic. `PhaseII_Objective` is the value after Phase II, `Objective` the value after Phase III |
| `milp_results.csv`, `milp_bounds.csv` | MILP with default solver settings and a time limit of 3600 s: best solution and best bound |
| `milp_from_matheuristic_results.csv` | MILP started from the matheuristic solution, 3600 s |
| `gurobi_norel_results.csv`, `gurobi_norel_bounds.csv` | MILP solver in the heuristic configuration (Gurobi-NoRel) |
| `greedy_results.csv` | Construction heuristic (Greedy) |
| `vns_s_results.csv`, `vns_s_seed_summary.csv` | Variable neighbourhood search (VNS-S): one row per seed, and best, average and worst value over five seeds |

`HR_full_K` is the number of high-risk nodes that receive all planned visits. `OutOfMemory` marks runs that exceeded the memory limit.

## Solution files

Each file in `solutions` holds the objective value and the routes of one solution reported in the paper.

- Matheuristic and VNS-S files list, for every UAV, the sequence of visited node identifiers without the depot. An empty list is an unused UAV. Arrival times follow from the sequence, since waiting is not allowed.
- MILP files list, for every UAV, the node sequence including the depot (node 1) and the arrival time at every stop.
- The Greedy solution of each instance is printed at the top of the corresponding VNS-S log.

No solution file exists for runs that ended without a feasible solution.

## Computing environment

Intel Core i5-13600K, 32 GB RAM, Ubuntu, Gurobi 13.0.3, Python 3.
