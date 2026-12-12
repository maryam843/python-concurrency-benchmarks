# Python Concurrency Benchmarks

[![CI](https://github.com/maryam843/python-concurrency-benchmarks/actions/workflows/ci.yml/badge.svg)](https://github.com/maryam843/python-concurrency-benchmarks/actions/workflows/ci.yml)

Adding threads or processes does not always make Python faster, and sometimes makes it slower. These tested benchmarks measure when threads, processes and MPI actually help, ending in a pipeline over 48,722,602<!-- claim: 06_nyc_taxi_pipeline/stage2_cpu.json | yearly.rows_raw | {:,} --> NYC taxi trips. Every parallel answer is checked against the sequential answer before its time counts.

## Key results

- **Processes beat threads for pure-Python work:** 4 processes ran 3.86x<!-- claim: 01_threads_vs_processes/threads_vs_processes_n10000000.json | rows[config=processes_2_per_function].speedup | {:.2f}x --> faster, while 4 threads were slightly slower (0.95x<!-- claim: 01_threads_vs_processes/threads_vs_processes_n10000000.json | rows[config=threads_2_per_function].speedup | {:.2f}x -->), because of Python's GIL.
- **MPI on real data:** 4 MPI processes summarised a year of taxi trips 2.61x<!-- claim: 06_nyc_taxi_pipeline/stage3_mpi.json | rows[ranks=4].speedup_vs_sequential | {:.2f}x --> faster than plain Python, with an identical result.
- **Parallel is not always faster:** `Pool.map` over a million tiny tasks ran at 0.352x<!-- claim: 03_connection_pool/pool_squares.json | rows[n=1000000,method=pool_map].speedup | {:.3f}x -->, slower than a plain loop.

**Tools:** Python, threading, multiprocessing, MPI (mpi4py), NumPy, pandas, PyArrow, SQLite, pytest, Hypothesis, GitHub Actions

## Data

- **NYC TLC yellow taxi trips, 2025:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), City of New York, under the NYC.gov terms of use.
- **UCI Air Quality** hourly temperatures (CC BY 4.0), plus generated workloads made in code.
- The datasets are downloaded by scripts into `data/` and never committed; tests use small synthetic files.

## Approach

1. **Answer first, then time:** each parallel version must match the sequential answer before its time is recorded. This caught an earlier parallel sum that silently overflowed.
2. **One timing method:** a warm-up run, then the median of several runs.
3. **Five small studies:** threads vs processes, a parallel sum six ways, a connection pool, a producer and consumer monitor, and MPI squares.
4. **A real pipeline:** download, clean and summarise a year of taxi data with threads, processes and MPI, then answer questions in SQLite.
5. **Results as data:** every result is a JSON file in `results/`, and CI fails if a number in a README differs from it.

## Limitations

- Every timing comes from one 4-core cloud VM, so the numbers will differ on other machines.
- MPI ran on one machine only, with no multi-machine test.
- Python's free-threaded build (no GIL) was not tested.

Full results tables are in each numbered folder's README.

## How to run

Python 3.12. The MPI parts need an MPI runtime first (Linux: `sudo apt install openmpi-bin libopenmpi-dev`).

```bash
pip install -r requirements-dev.txt && pip install -e .
pip install -r requirements-mpi.txt
python -m pytest -q
python tools/run_benchmarks.py      # regenerates results/ and figures/ (downloads the datasets)
```

## Repo structure

```text
python-concurrency-benchmarks/
  src/bench_common/          shared timing (warm-up, median) and JSON result writer
  01_threads_vs_processes/   pure-Python loops on threads vs processes, plus the notebook
  02_parallel_sum/           sum of 1 to n: threads, Queue, shared Array, Pool.map, NumPy
  03_connection_pool/        semaphore-guarded pool; squares with Pool and executors
  04_sensor_monitor/         sensor threads, queue, Condition; replays UCI temperatures
  05_mpi_multi_node/         MPI squares with Gatherv or reduce; scaling runner
  06_nyc_taxi_pipeline/      download, clean and summarise, MPI, SQLite (sql/)
  results/                   every result as JSON, with machine details
  figures/                   SVG charts drawn from results/
  tools/                     run_benchmarks, make_figures, check_readme_claims, pii_scan, ...
  tests/                     shared tests and synthetic fixtures
  docs/DECISIONS.md          the reason for each design choice
```

Each numbered folder has its own README and tests.

## Licence and credits

Code under the MIT licence, see [LICENSE](LICENSE).

- NYC Taxi and Limousine Commission (TLC) Trip Record Data, City of New York, used under the NYC.gov terms of use; the TLC gives no guarantee of accuracy.
- De Vito, S. (2008). Air Quality [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C59K5F. CC BY 4.0.
- `05_mpi_multi_node/calculate_squares.py` and the mpi4py send/recv example in `05_mpi_multi_node/mpi_program.py` were supplied with the original exercise and are modified here; the section headings of the folder 01 notebook also come from the original exercise. Details and the library list are in [CREDITS.md](CREDITS.md).
