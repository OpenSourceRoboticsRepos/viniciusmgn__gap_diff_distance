# CLAUDE.md

## What this is

Experiment scripts for "A Differentiable Distance Metric for Robotics Through Generalized
Alternating Projection" (Gonçalves et al., RA-L 2026, arXiv 2507.01181). The method itself
(a differentiable distance between convex objects obtained by generalising von Neumann's
alternating projection with smooth "k-P2S" projections) is **not in this repo**: it lives in
the UAIBot package (`pip install uaibot`, C++ binding `uaibot_cpp_bind`), reached through
`compute_dist(..., h=..., eps=..., tol=..., no_iter_max=...)` on objects, robots
(`Robot.compute_dist`, `Robot.compute_dist_auto`) and `Utils.compute_dist`. `h=0, eps=0`
gives the plain Euclidean distance (GJK).

## Files

- `paper_experiment.py` — Franka Emika (modified model in `create_franka_emika_3_mod.py`)
  reaching a target inside an arch of three boxes with a CBF-QP velocity controller
  (obstacle, self-collision and joint-limit constraints). `mode = 1` proposed distance
  (h=0.1, eps=0.01), `mode = 0` Euclidean. 35 s at dt=0.01 s; plots the last joint's input
  and saves a UAIBot HTML animation (`control_sim.html`).
- `time_comparison.py` — 8 h values x 500 random box/cylinder pairs: time of the proposed
  distance vs. Euclidean distance. Upstream bug: `time_ours` is never appended (the final
  `stats.mean([])` raises); the docker runner patches this in memory.
- `scalability_sizes.py` — random polytopes with 5..100 faces, 50 pairs x 8 h each; mean time
  vs number of faces and failure (non-convergence) percentage.
- `utils_paper.py` — random object / polytope generators.

All scripts call `matplotlib.use('Qt5Agg')` and `plt.show()`; parameters are hard-coded at
the top of each file.

## Build / run

No build: `pip install uaibot` (1.2.7 = newest release; manylinux_2_34 wheels for Python 3.10-3.13).

## Docker (replication)

- `Dockerfile`: python:3.12-slim-bookworm + uaibot 1.2.7, numpy, scipy, matplotlib; CPU only.
- `docker/run_script.py`: headless wrapper (Agg backend, `plt.show` -> PNG, `sim.save` -> /out,
  `--set name=value` parameter overrides, `--fix-time-comparison`, records task error and
  true Euclidean min distances per control step for `paper_experiment.py`, dumps results.json).
- `docker/arxiv_convergence.py`: re-run of arXiv v1 Sec. IV-A (10-face polytopes, h=0.1, eps=0.01, tol=1e-3).
- `docker/run_demo.sh` (default CMD): runs all of the above, then `docker/evaluate.py` prints
  comparison tables and `[demo] RESULT: PASS|FAIL`.

```
docker build -t osrr/viniciusmgn__gap_diff_distance:demo .
docker run --rm --cpus=3 --user $(id -u):$(id -g) --name osrr_gapdist -v $PWD/out:/out osrr/viniciusmgn__gap_diff_distance:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/viniciusmgn__gap_diff_distance:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/viniciusmgn__gap_diff_distance:demo osrr/viniciusmgn__gap_diff_distance:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
