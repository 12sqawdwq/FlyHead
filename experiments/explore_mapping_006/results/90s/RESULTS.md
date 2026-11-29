# Mapping 006 · 90-second offline controller comparison

## Protocol

The previous five-controller comparison was rerun with a 90-second simulation limit. The run reused the `real_console_map` map package, the five scenes (clear, static obstacle, head-on, crossing, and combined dynamic obstacles), and the scan-noise seeds 7, 11, and 19. It completed all 75 planned trials. All motion was simulated.

The comparison used Navigator alone, Navigator with an equal-authority geometry reflex, Navigator with the FlyWire v783 reflex, Nav2 Jazzy MPPI 1.3.14, and SAC-R-PV-STAM v11 with the published seed-42 checkpoint. “Seed” in the result tables means the trial's scan-noise seed.

Both cutoffs are evaluated from the same 90-second rerun. A trial counts as a timeout at a cutoff if no arrival or contact has occurred by that time. Arrival times are measured in simulation seconds from trial start.

## Results

Each cell contains arrivals / contacts / timeouts.

| Controller | 33 s | 90 s | Arrivals after 33 s |
| --- | ---: | ---: | ---: |
| Navigator | 3 / 6 / 6 | 9 / 6 / 0 | 6 |
| Navigator + equal-authority geometry reflex | 3 / 0 / 12 | 15 / 0 / 0 | 12 |
| Navigator + FlyWire reflex | 9 / 0 / 6 | 15 / 0 / 0 | 6 |
| Nav2 MPPI | 3 / 6 / 6 | 3 / 6 / 6 | 0 |
| SAC-R-PV-STAM | 1 / 5 / 9 | 7 / 5 / 3 | 6 |
| **Total** | **19 / 17 / 39** | **49 / 17 / 9** | **30** |

An additional 30 trials reached the goal by 90 s, with the contact count holding at 17. Both reflex groups reached all 15 goals without contact at 90 s. The FlyWire reflex reached six more goals than the geometry reflex by 33 s. In the crossing scene, the geometry reflex arrived in 49.6–50.9 s across three trials, compared with 62.2–65.5 s for the FlyWire reflex. These results describe this map, scenario set, and controller configuration.

Compared with the previous standalone 33-second run, one trial changed classification at 33 s. The FlyWire reflex in the combined dynamic scene, seed 11, reached the goal at 28.5 s on this rerun. The earlier trial timed out.

## Data and provenance

- [Cutoff counts](cutoffs.csv) contains 30 controller and controller-by-scene rows.
- [Trial cutoffs](trial_cutoffs.csv) contains the classifications and final duration for all 75 trials. The directory field is the trial identifier in the run archive.
- [Late arrivals](late_arrivals.csv) records the actual arrival times of all 30 trials that arrived after 33 s and by 90 s.
- [Run manifest](run_manifest.json) records the run ID, the prior run ID, the base commit, and input fingerprints. The CSV checksums refer to the original Anteng exports before line-ending normalization.

Run ID `20261129T144624Z_five_controller_v003_90s_2dh2`. The experiment scripts were untracked in the Anteng worktree at execution. Reproducing the run requires that script snapshot, the map package, and the controller artifacts. The raw trajectories and batch log are kept with the run archive.
