# CLAUDE.md

## What this is

MRP-Bench (Bosch Research), the code of "A Benchmark for Multi-Robot Planning in Realistic,
Complex and Cluttered Environments" (Schaefer et al., ICRA 2023, DOI 10.1109/ICRA48891.2023.10161005).
It benchmarks multi-robot path planning (MAPF) algorithms *end to end*: a schedule is computed on a
grid derived from the Open-RMF navigation graph of a realistic Gazebo world (warehouse, office,
airport terminal), then executed by simulated TurtleBot3s with Nav2 (one stack per robot) via
Open-RMF + free_fleet, while `/fleet_states` is recorded and execution metrics are computed.

ROS 2 **Galactic** on Ubuntu 20.04 (Python 3.8). Algorithms come from external binaries:
libMultiRobotPlanning (CBS, ECBS, CBS-TA, ECBS-TA, A*) and EECBS; task allocation via OR-Tools.

## Layout

- `bench_ws/bench_pkg/bench_pkg/bench_node.py` -- Bench Manager node: subscribes `/map_markers`
  (RMF nav graph), builds a `CellGrid` (`structures/cellGrid.py`, cell size `cellSize`), draws
  random starts/goals (`randomSeed`, `numAgents`), runs task allocation (`task_allocation.py`) and the
  chosen planner (`integrations/libMultiRobotPlanning.py`, `integrations/mapf.py`), converts the
  schedule to RMF `PathRequest`s, waits for all robots in `/fleet_states`, sends paths, signals
  completion/failure via flag files in `/tmp`.
- `bench_pkg/metric_collector.py` -- `MetricCollector` (writes `<basePathToOutFiles>/<timestamp>.yaml`)
  and `BagAnalyzer` (post-execution metrics from the rosbag: goals reached, execution time, min.
  inter-robot distance, blocked time).
- `bench_pkg/param/base_config.yaml`, `docker_config.yaml` -- configuration; the active one is
  `config.yaml` (git-ignored, copied from one of these; read from the *installed* share dir).
- `launch/top_level_launch.py` -- orchestrator (plain Python, not a launch file): starts
  `benchmark_sim_launch.py` (bench_node + RMF common + Gazebo), waits for the ready flag, starts
  `single_nodes.py` (free_fleet server, tf2 bridge, `ros2 bag record /fleet_states`), spawns robots
  in batches of 3 via `robot_instances.py` (Gazebo spawn + Nav2 + free_fleet client per robot),
  then polls flags until goals reached / timeout.
- `launch/mrp_bench_maps/` -- ament package with the RMF `.building.yaml` maps; at build time
  `rmf_building_map_tools` generates the Gazebo worlds, nav graphs and downloads Fuel models.
  Nav2 needs `<map>/<map>.pgm` occupancy maps (not in git).
- `gazebo_plugin_ws/src/grid_creator_plugin` -- Gazebo world plugin that ray-traces the world into
  `./map.pgm` (only if that file does not exist in gzserver's cwd).
- `tf2_bridge_ws/` -- relays per-robot tf.
- `experiments/` -- `run_benchmarks.py` (parameter sweeps), `analyze_bags_folder.py`,
  `yaml_to_csv.py`, `statistics_playground.py`.

## Build / run (native)

See `Installation.md`: Open-RMF galactic from source in `rmf_ws` (symlinked into the repo, with a
patch to `rmf_building_map_tools/building_map/building.py` adding the grid plugin), free_fleet,
Nav2 + turtlebot3 debs, libMultiRobotPlanning, then `colcon build` in the repo root and
`python3 launch/top_level_launch.py`.

## Docker

- `docker/Dockerfile` (upstream) -- expects the *parent* folder as build context; it no longer builds:
  the pre-traced maps download (`bwsyncandshare.kit.edu/.../download`) returns 404.
- `docker/Dockerfile.demo` (replication) -- context = repo root; everything pinned to the
  upstream era (2023-02-22) via `docker/pin_repo.sh`; RMF built in `/mrp_bench/rmf_ws`, the repo
  overlaid in `/mrp_bench/mrp_bench`; maps re-traced at build time by `docker/trace_map.sh` with the
  repo's own grid plugin (`docker/patch_building_py.py` applies the Installation.md patch). Fuel models
  are fetched by `docker/fetch_fuel_models.py` (RMF's downloader no longer finds them; without them the
  worlds load without shelves/furniture). Default demo: warehouse, 3 agents, ECBS, seed 333 (~3 min).

```
docker build -f docker/Dockerfile.demo -t osrr/boschresearch__mrp_bench:demo .
docker run --rm --name osrr_mrpbench --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=43 \
    -v $PWD/experiments_out:/experiments osrr/boschresearch__mrp_bench:demo
```

`docker/run_demo.sh` (default CMD) sets the config from env (`MAP`, `NUM_AGENTS`, `ALGO`, `SEED`,
`RECORDING_TIMEOUT`) via `docker/demo_config.py`, runs `launch/top_level_launch.py`, analyzes the
new bag with `experiments/analyze_bags_folder.py` and prints `[demo] RESULT: PASS|FAIL`
(PASS = valid schedule found and all goals reached).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/boschresearch__mrp_bench:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/boschresearch__mrp_bench:demo osrr/boschresearch__mrp_bench:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
