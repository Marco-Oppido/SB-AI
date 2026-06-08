# SBA Repository Guide

This repository contains the manuscript source, proofbench code, generated artifacts, and benchmark scaffolds for the Specular Bit Architecture (SBA) manuscript.

## Key Paths

- `main.tex` — manuscript source.
- `main.pdf` — compiled manuscript PDF, when generated locally.
- `references.bib` — bibliography database.
- `figures/` — manuscript figures.
- `sba_theory_proofbench.py` — canonical proofbench entrypoint.
- `verify_manuscript_sync.py` — manuscript/artifact consistency check.
- `reproduce.sh` — deterministic quick reviewer check.
- `requirements.txt` and `requirements.lock` — Python dependency lists.
- `tests/` — standalone unit tests.
- `outputs/` — canonical manuscript-facing generated artifacts.
- `outputs/required_results_macros.tex` — TeX macros imported by `main.tex`.
- `benchmarks/` — toy diagnostics, real-NLP scaffolds, and benchmark scripts.
- `benchmarks/real_nlp/` — optional GLUE/RTE hook plus ANLI/Qwen hidden-state SBA axis-head evaluation scripts and artifacts.

## Setup

Use Python 3.10 or newer. Do not create a virtual environment inside this repository unless your local workflow requires it outside the checkout.

```bash
python3 -m pip install -r requirements.lock
```

Optional ML/RTE runs require the additional packages listed in:

```text
benchmarks/real_nlp/requirements-optional.txt
```

## Recommended Run Order

1. Run the quick deterministic reviewer check.
2. Run manuscript/artifact synchronization.
3. Run the full proofbench to a separate review directory.
4. Only if intentionally refreshing checked-in artifacts, regenerate into `outputs/`.
5. Rebuild the manuscript PDF.

## Commands

### Quick Reviewer Check

```bash
./reproduce.sh
```

Equivalent direct command:

```bash
python3 sba_theory_proofbench.py --quick --outdir outputs_quick_check --run-id quick-review --ai-benchmark-seed 20260429
diff -u outputs/quick_review_expected.json outputs_quick_check/quick_review.json
python3 verify_manuscript_sync.py
```

### Full Non-Destructive Proofbench Run

```bash
python3 sba_theory_proofbench.py --all --outdir outputs_review_run --run-id sba-review-2026-05-18 --ai-benchmark-seed 20260429
python3 verify_manuscript_sync.py
```

### Canonical In-Place Artifact Regeneration

Use this only when intentionally updating manuscript-facing generated artifacts.

```bash
python3 sba_theory_proofbench.py --all --outdir outputs --run-id sba-canonical-refresh --ai-benchmark-seed 20260429
python3 verify_manuscript_sync.py
```

Review changes to `outputs/`, especially:

- `outputs/required_results_macros.tex`
- `outputs/theorem_level_results.json`
- `outputs/model_layer_results.json`
- `outputs/strict_local_conflict_filter_summary.json`
- `outputs/formal_self_healing_summary.json`
- `outputs/required_results_bundle.json`

### Focused Proofbench Modes

```bash
python3 sba_theory_proofbench.py --enumerate --outdir outputs_enum_check
python3 sba_theory_proofbench.py --symbolic --outdir outputs_symbolic_check
python3 sba_theory_proofbench.py --ai-llm-validations --outdir outputs_ai_check
python3 sba_theory_proofbench.py --tests --outdir outputs_test_check
```

### Unit Tests

```bash
python3 -m unittest discover -s tests
```

### Toy Benchmark Reproduction

```bash
python3 benchmarks/scripts/evaluate_toy_benchmarks.py --outdir benchmarks/out --compare-to outputs --check
```

### Fresh Architecture Ablation Protocol

Use this only for a new scientific experiment after the locked primary result. The protocol trains architecture variants, selects exactly one candidate on development metrics, freezes a manifest, and then optionally runs the held-out test once.

Recommended first pass writes the selected candidate and exact freeze/evaluation commands without touching the held-out split:

```bash
python3 colab_tools/run_sba_ablation_protocol.py \
  --features benchmarks/real_nlp/features_qwen_anli/qwen_anli_hidden_features.pt \
  --baseline-predictions benchmarks/real_nlp/results_anli/anli_lexical_baseline_predictions.csv \
  --ablation-outdir benchmarks/real_nlp/results_anli/architecture_ablation_v4_dev \
  --locked-outdir benchmarks/real_nlp/results_anli/architecture_ablation_v4_locked \
  --ablation-script benchmarks/real_nlp/scripts/ablate_qwen_sba_architecture.py \
  --freeze-script benchmarks/real_nlp/scripts/freeze_sba_eval_manifest.py \
  --evaluator-script benchmarks/real_nlp/scripts/evaluate_qwen_sba_encoder.py \
  --no-run-heldout
```

Inspect `selected_ablation_protocol.json`. If the selected candidate passes the declared dev gates and is scientifically worth testing, run the same command without `--no-run-heldout` to freeze and score the held-out test exactly once:

```bash
python3 colab_tools/run_sba_ablation_protocol.py \
  --features benchmarks/real_nlp/features_qwen_anli/qwen_anli_hidden_features.pt \
  --baseline-predictions benchmarks/real_nlp/results_anli/anli_lexical_baseline_predictions.csv \
  --ablation-outdir benchmarks/real_nlp/results_anli/architecture_ablation_v4_dev \
  --locked-outdir benchmarks/real_nlp/results_anli/architecture_ablation_v4_locked \
  --ablation-script benchmarks/real_nlp/scripts/ablate_qwen_sba_architecture.py \
  --freeze-script benchmarks/real_nlp/scripts/freeze_sba_eval_manifest.py \
  --evaluator-script benchmarks/real_nlp/scripts/evaluate_qwen_sba_encoder.py \
  --reuse-ablation
```

Do not iterate on held-out results. If the ablation fails, report it as a failed ablation and start a separate future experiment with a new dev-only selection rule.

### Locked Held-Out ANLI Axis-Head Result

The current primary empirical diagnostic is a frozen held-out ANLI axis-head evaluation. Thresholds were selected on development data, manifests were frozen before held-out test scoring, and the result should be read as an axis-head diagnostic rather than a general LLM reliability claim.

Primary locked artifacts are stored under:

```text
benchmarks/real_nlp/results_anli/trained_encoder_contradiction_recall_v3/locked_primary_results/
```

| config | thresholds | accuracy | macro-F1 | positive recall | contradiction detection | opposite confusion | over-neutralization | delta accuracy vs baseline | p-value |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| balanced primary | +0.40 / -0.35 | 0.3431 | 0.3220 | 0.1654 | 0.2787 | 0.0922 | 0.6398 | 0.0691 | 9.75e-10 |
| safety-first ablation | +0.55 / -0.30 | 0.3256 | 0.2864 | 0.0720 | 0.3192 | 0.0859 | 0.6759 | 0.0516 | 5.91e-06 |

The balanced configuration is the manuscript-facing primary result. The safety-first configuration is retained as an ablation showing the tradeoff between contradiction detection, entailment recovery, and conservative neutralization. Both configurations substantially reduce opposite-pole confusion relative to the lexical baseline, but both retain high over-neutralization.

To audit the locked result set on a full checkout with artifacts present:

```bash
python3 - <<'PYLOCKED'
import json
from pathlib import Path

root = Path('benchmarks/real_nlp/results_anli/trained_encoder_contradiction_recall_v3/locked_primary_results')
for name in ['anli_balanced_test_eval_primary.json', 'anli_safety_first_test_eval_ablation.json']:
    data = json.loads((root / name).read_text())
    print(name)
    print('  thresholds:', data['thresholds'])
    print('  accuracy:', data['metrics']['full_axis_accuracy'])
    print('  macro_f1:', data['metrics']['macro_f1'])
    print('  opposite_confusion_rate:', data['metrics']['opposite_confusion_rate'])
    print('  frozen_before_held_out_test:', data['frozen_manifest']['frozen_before_held_out_test'])
PYLOCKED
```


### Optional GLUE/RTE Hook

Run only when local RTE data or an uploaded `uploads/RTE.zip` is available.

```bash
python3 benchmarks/real_nlp/scripts/download_glue_rte.py --zip uploads/RTE.zip --outdir benchmarks/real_nlp/data
python3 benchmarks/real_nlp/scripts/evaluate_rte_lexical_baseline.py --data benchmarks/real_nlp/data/RTE/dev.tsv --outdir benchmarks/real_nlp/results
python3 benchmarks/real_nlp/scripts/train_rte_sparse_encoder.py --outdir benchmarks/real_nlp/results_trained_encoder
python3 benchmarks/real_nlp/scripts/evaluate_rte_hf.py --backend lexical --data benchmarks/real_nlp/data/RTE/dev.tsv --outdir benchmarks/real_nlp/results --limit -1
MODEL_ID=Qwen/Qwen2.5-1.5B-Instruct LIMIT=50 OUTDIR=benchmarks/real_nlp/results_hf \
  benchmarks/real_nlp/scripts/run_full_ml_runtime.sh
```

### Manuscript Build

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

To inspect the proofbench CLI:

```bash
python3 sba_theory_proofbench.py --help
```

## Reviewer Artifact Checklist

Check these files first when auditing a generated bundle:

- `outputs/reviewer_quickstart.txt`
- `outputs/theorem_level_results.json`
- `outputs/model_layer_results.json`
- `outputs/required_results_bundle.json`
- `outputs/reviewer_artifact_checklist.json`
- `outputs/strict_local_conflict_filter_summary.json`
- `outputs/formal_self_healing_summary.json`
- `outputs/ai_llm_validation_summary.json`
- `outputs/ai_semantic_annihilation_summary.json`
- `outputs/ai_contradiction_resolution_comparison_summary.json`
- `outputs/ai_minimal_llm_prototype_summary.json`
- `outputs/ai_bounded_context_horizon_summary.json`
- `outputs/ai_toy_baseline_comparison.csv`
- `outputs/required_results_macros.tex`
- `outputs/unit_test_report.txt`
- `outputs/checksums_sha256.txt`

## Notes

- `outputs/` is the canonical checked-in artifact directory used by the manuscript.
- `outputs_*` directories are comparison, review, or development runs unless explicitly documented otherwise.
- `verify_manuscript_sync.py` must pass before treating regenerated artifacts and manuscript constants as synchronized.
- Proofbench outputs are finite-case checks, implementation audits, and diagnostics; they do not replace the symbolic proofs in the manuscript appendices.
- The locked ANLI axis-head result is a frozen diagnostic of the declared-conflict interface, not a claim that SBA is a general truthfulness mechanism or a universal LLM reliability improvement.
