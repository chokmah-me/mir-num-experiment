# AGENTS.md — mir-num-experiment

Empirical validation of the compiler-as-NUM hypothesis via patched MIR JIT. Paper + dataset are Zenodo deposits; this tree is the harness.

## Commands

```powershell
pwsh ./scripts/full-pipeline.ps1
```

Manual path (after cloning + patching MIR):

```powershell
# patches: patches/01-mir-h-shadow-price.patch, patches/02-mir-gen-c-logging.patch
gcc -O2 -I./mir src/test-num-experiment.c mir.c mir-gen.c -o test-num-experiment -lm
./test-num-experiment baseline
pip install -r scripts/requirements.txt
python src/analyze-num.py results/*.csv
```

README's `src/requirements.txt` path is stale; deps are `scripts/requirements.txt`.

## Work rules

- Condition argument is required: `baseline | uniform | skewed | perturbed`.
- Published Spearman / Cohen / perturbation numbers live in the preprint. Re-runs write CSVs; do not silently overwrite `results/` without a receipt.
- Phase 2 PoC is `phase-2-poc/`, not the v1 harness.

## Pointers

- `README.md` — papers and data DOIs
- `docs/REPRODUCTION.md`
- `scripts/full-pipeline.ps1`
