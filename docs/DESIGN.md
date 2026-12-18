# Connected-vehicle edge orchestrator: design (decided, rev 6)

CPS Wireless Communications project, Shishir + Nick. Brief: `../../Lectures/Project/2026-Wireless-Project_v4.pdf`.
Deadlines: ideas presentation 8 Dec, one slide by 18 Dec, demo after winter break.
Rev 2 (2 Dec) takes in the code review of MintEDGE (see "Changes in rev 2").

## Roles
- **Shishir:** the whole Wireless Communications project (algorithm, simulator fixes, metrics, visualisation, slide).
- **Nick:** the whole FSHS project.

## Objective
Minimise infrastructure energy while every accepted request meets its deadline.
Unserved demand is rejected and counted, never silently dropped.

## Decisions

| # | Topic | Decision |
|---|-------|----------|
| D1 | Granularity | Allocate per (BS, service) flow at each orchestrator interval (60 s), through `get_allocation(demand_matrix)`. No per-task placement. A flow may be split across servers, but only when it has to be. Place flows with the least deadline slack first. |
| D2 | Server states | Each server is ACTIVE, STANDBY or OFF, and the state persists across intervals. STANDBY = on but emptied: `_pick` skips it unless ACTIVE servers can't fit the flow. Otherwise the closest-server effect refills it. At the first call, every server is STANDBY. |
| D3 | Consolidation | After placement, try to empty the least-loaded ACTIVE servers by moving their flows to other ACTIVE servers, if all of them still meet deadline, CPU and link limits. Emptied servers go to STANDBY. This is the "drop" heuristic for facility location. **Without it nothing ever goes idle:** all servers start on and identical servers have equal compute energy, so λ=0 just picks the closest server. (Evidence: the 22 Nov greedy run has all 20 servers loaded at about 5.5 servers' worth of total utilisation, 4440 W idle.) |
| D4 | Switch-off | STANDBY becomes OFF after **180 s (3 intervals)**. `energy.py` charges 918 W for 20 s after switch-on **and after switch-off** (`last_onoff_time` is set in both). That makes the break-even off period about 145 s. Compute the timer from the settings, not hard-coded. Ask Blas whether the switch-off charge is intended. If it gets fixed, break-even drops to about 63 s. |
| D5 | Radio | Airtime model: `t_u = tx_time_at_user_rate / (1 - rho_BS)`, where rho_BS = the BS's airtime load (sum of bits/s ÷ per-user rate). The per-user rate comes from `get_user_rate` (Shannon, log-distance). Feasibility uses the worst (cell-edge) user on the BS. Use the same model in the policy and in the simulator's delay accounting. Equal bandwidth split was dropped as too pessimistic: at 10 req/s × 1600 B, 50 cars use about 5 % of airtime. |
| D6 | Return path | Treated as negligible, per the brief: set the output sizes to 0 in `settings.SERVICES`. |
| D7 | CPU share | MintEDGE allocates per (service, server). Share = max(load / capacity, workload / (tightest remaining time × capacity)). A flow's cost uses the *increase* in that share. Use our own allocation matrix: the inherited `_calculate_cpu_alloc_matrix` reuses the last service's `t` for every service. Leftover CPU is handed out as the greedy does (no energy cost in this model). |
| D8 | Pick rule | `cost = Δpower [W] + λ × importance × Δshare`, with λ in watts. Sweep λ ∈ {0, 0.01, 0.1, 1, 10}. One hop for 100 vehicle req/s costs about 8 mW, so the trade-off should show around 0.1 W. `importance` = demand-weighted closeness, scaled 0–1. Order of preference: ACTIVE, then STANDBY, then wake an OFF server with the highest importance. |
| D9 | Overload | Infeasible flows are left out of the assignment matrix and counted as rejected. `_get_max_acceptable` already scales demand down, but guard against `MintEDGEAllocationError` anyway. |
| D10 | Services | **Cars only** (no pedestrians or stationary users). Video and AR (1.5 MB) can't meet 15–30 ms at the cell edge. Three vehicle services (bytes in, ops/request, req/s, deadline): `connected_vehicles` 1600 B, 14 000, 10, 5 ms (safety); `navigation` 50 KB, 50 000, 1, 50 ms (HD map); `infotainment` 100 KB, 30 000, 1, 200 ms. The spread of deadlines gives the slack-first ordering something to do. |
| D11 | Reproducibility | SUMO is started with `--random`, so `--seed` doesn't fix traffic. Replace it with `--seed <n>` in both libsumo.start calls in `mobility.py`. |
| D12 | Backhaul rejection | `_reject_requests` can over-reject (even return negative counts) when a link is tight. Fix this before any link-capacity sweep. |
| D13 | Energy | Server idle + dynamic + boot/off transitions, and backhaul at 5.9 nJ/bit. With cars only, backhaul is about 2 W against 4440 W idle (the earlier 40 W came from the 1.5 MB video). No BS static power: it isn't modelled and is the same for every policy. |
| D14 | Common random numbers | Split the random generator: one stream for mobility, and one request stream per car, seeded from (seed, car id). Then every policy sees exactly the same traffic for a given seed, and differences between runs come from the policy alone. |
| D15 | Greedy baseline | Leave the built-in greedy's own logic unchanged: its feasibility check still assumes the 1 m radio rate, and it still uses the inherited CPU allocation. Its results are measured with the same simulator fixes (D5, D6, D11, D12, D14), so the comparison is fair, and any late requests it causes count against it. |

## Policies compared
1. **ClosestGreedy:** MintEDGE's built-in `AllocationStrategy`, with the same simulator fixes (D5, D6, D11, D12) so the comparison is fair.
2. **EnergyAwareAllocation, λ = 0:** energy only.
3. **EnergyAwareAllocation, λ > 0:** with importance.

Optional: EnergyAware without consolidation (D3), to show how much consolidation contributes.

## Metrics (Nick)
- Acceptance ratio **and** deadline-met ratio, logged separately. They differ because of Poisson bursts, cars changing BS mid-interval, and the simulator's delay check.
- Total energy (J), split into idle, dynamic, transitions and backhaul.
- Delay: mean and p95. This needs new logging, because only mean delays are saved now. Also report slack.
- Backhaul utilisation per link (mean, peak).
- Mean servers ACTIVE, STANDBY and OFF; number of on/off events.

Logging fixes (done 18 Dec):
- Links listed in both directions were created twice; now one link per pair of base stations (`simulation.py`).
- `max_delay_*` stored the last value; now it keeps the largest delay of the second (`infrastructure.py`).
- New columns: `mean_delay_{service}` and `p95_delay_{service}` per second, over all base stations, and `link_util_mean` / `link_util_max` (reserved bits/s over capacity).
- A rerun to the same output file overwrites it instead of appending, and the rows after the last full interval are saved at the end of the run.

## Interface between algorithm and metrics
- The strategy exposes `last_stats` (servers per state, importance per server, planned acceptance, slack per flow). `save_kpis` merges it into each row.
- Strategy chosen by a setting (`POLICY`), not the hard-coded line at `orchestrator.py:60`.
- Run naming: `results/{policy}_lam{λ}_{changes}_s{seed}.csv`, plus `_t{time}` when the run is not 1200 s.
- Scripts (tracked in git): `scripts/run.py` (one run, settings changed as NAME=value), `scripts/run_all.sh` (every experiment, then the summary), `scripts/summary.py` (one row per result file).

## Experiments
- Fixed seeds, 5 seeds per point, report mean ± std.
- Runs must be much longer than 120 s so switch-offs happen. Default 1200 s (20 intervals). An 1800 s run takes about 15 min, so run seeds in parallel (8 cores) and start with 3 seeds; go to 5 only for the final plots.
- Sweep one parameter at a time around the default: vehicle count; number and placement of servers (`SHARE_OF_SERVERS`); server CPU capacity; λ; BS layout (2–3 operators or cities).

Sanity checks first:
- One server, light load: all policies agree.
- Deadline shorter than the radio delay: everything is rejected.

## Implementation order (Shishir)
1. Simulator fixes: D11 seeds, D12 rejection, D6 output sizes, D10 services, a `POLICY` setting.
2. D5 radio model in the simulator's delay accounting.
3. `mintedge/energy_aware_allocation.py`: `EnergyAwareAllocation(AllocationStrategy)`. (The name `EnergyAware` is already taken by the class in `energy.py`.) Methods: `get_allocation`, `_importance`, `_radio_delay`, `_extra_share`, `_pick`, `_place`, `_consolidate`, `_update_states`, `_build_matrices`.
4. `last_stats` and the `save_kpis` merge.
5. Sanity checks, then sweeps.

## Changes in rev 2
- Added consolidation (D3) and the STANDBY state (D2).
- Switch-off timer: 120 s → 180 s.
- Radio: equal bandwidth split → airtime load.
- λ: now in watts.
- Return path: kept → output sizes set to 0.
- Services: added cars-only.

## Changes in rev 3 (2 Dec, after steps 1–2)
- D10: concrete service parameters.
- D13: backhaul about 2 W with cars only.
- New: D14 (common random numbers), D15 (greedy unchanged).
- Experiments: 1200 s default, 3 seeds first.
- Steps 1–2 done (seeds, rejection fix, outputs 0, cars only, POLICY setting, radio model), uncommitted on `energy-aware`. Per-step patches saved in `docs/patches/`.
- New decisions: seeds (D11) and the backhaul-rejection fix (D12).
## Changes in rev 4 (18 Dec)
- Roles: Shishir does all of Wireless Communications, Nick all of FSHS.
- Logging fixes done (see Metrics). Scripts moved from `docs/` to `scripts/`, results go to `results/` (CSV files stay out of git).
- Sanity check 1 (one server, 100 cars, 300 s): greedy and EnergyAware give identical numbers (76.05 % accepted, 103.24 kJ). Passed.
- Sanity check 2 (1 µs deadline, 40 s): both policies accept 0 %. Passed. Greedy's own check also rejects everything, because the deadline is negative before the radio delay is even counted.
- The rejections are not caused by either policy: at light load both reject the same 24 %. Most likely cause: allocations per base station are only refreshed every 60 s, so requests from cars that move into a base station with no capacity reserved for them are rejected. With few cars, each handover is a bigger share of the traffic.
- Dec 4 results kept in `results/old_dec4/`. The logging fixes do not change acceptance or energy (the duplicate links carried no traffic).
## Changes in rev 5 (18 Dec, demo runs)
- `scripts/run.py` has `--name` to give a short file name to long changes (for example a SERVERS list).
- New `scripts/run_demo.sh`: 20 runs (both policies each) for the demo. Seeds 2 and 3 of the default; radio with BS_BANDWIDTH 20 and 50 MHz and PATHLOSS_EXPONENT 2.2 and 2.5; server capacity half and double; KPN instead of Vodafone in Maastricht; Enschede and Hengelo with Vodafone. It downloads the Enschede map once before the parallel runs.
- 60 s checks of EnergyAware (in `results/checks/`, not results): 20 MHz bandwidth accepts 48.5 %, path loss 2.5 accepts 26.4 % (cells run out of airtime, so the radio delay alone breaks the deadline), half capacity 95.6 % with 15 servers active, KPN 96.3 %. Enschede was not checked here (no map download from this machine).
- Short test files and the 300 s version of sanity check 1 moved to `results/checks/` so the summary only shows the real experiments.

## Changes in rev 6 (18 Dec, demo results)
- run_demo.sh done. The Enschede map download before the runs failed (Overpass busy, 504), but the runs themselves downloaded it, so the Enschede results are valid (34 servers).
- Seeds 1-3: saving 28.5 % each, spread under 0.1 %.
- Capacity: double 46 % saving (4 servers active); half 4 % saving, but EnergyAware 93.0 % on time against 85.8 % for greedy.
- KPN (15 servers): 20 % saving, same on time. Enschede (34 servers): 43 % saving, but EnergyAware 90.7 % on time against 92.6 %.
- Radio: 50 MHz and path loss 2.2 change little. 20 MHz and path loss 2.5 make the radio the bottleneck: greedy 67.6 % and 26.3 % on time, EnergyAware 60.7 % and 16.7 %. Cause: `_radio_delay` uses the worst user of the cell, so a whole flow is rejected when the cell-edge user cannot make the deadline. First improvement: admission per user or for a share of the users.
