# Rule 30 Band SAT Sweep (Kissat) — Resumable (Fixed)

Includes:
- `gen_cone_block_dimacs.py` — CNF generator (exact)
- `run_kissat_sweep.sh` — sweep runner with:
  - resume (OUTDIR/done.set)
  - chunking (WORD_START/WORD_END)
  - correct handling of Kissat exit codes under TIMEOUT_SECS (10=SAT, 20=UNSAT, 124=TIMEOUT)

## Quick start
```bash
chmod +x run_kissat_sweep.sh
./run_kissat_sweep.sh
```

## Example
```bash
P_START=13 P_END=20 OUTDIR=run_full KISSAT_OPTS="--quiet" ./run_kissat_sweep.sh
```

## Chunking
```bash
P_START=20 P_END=20 WORD_START=0 WORD_END=1023 OUTDIR=run_p20_chunk1 ./run_kissat_sweep.sh
```

Re-run the same command to resume (it will skip completed p,w pairs).
