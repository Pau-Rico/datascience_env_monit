# Block 2: Local Python fallback

This project bootstraps a synthetic two-year daily GPP series and prints its
mean and 95% confidence interval. The Python script runs locally; a cluster
account is not needed for this fallback.

Pull-test note: changes committed from another checkout can be brought in with
`git pull`.

## Run

From the project folder in PowerShell:

```powershell
.venv\Scripts\python.exe scripts\cluster_hello.py 200
```

Omit `200` to use the script's default of 5,000 resamples.

## Files

- `scripts\cluster_hello.py` - bootstrap analysis
- `jobs\hello_py.sh` - Slurm job script for bwUniCluster
- `docs\STORAGE.md` - note on local output and storage

## Author

Pau-Rico

Pau-Rico - 2026-12-04
