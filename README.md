# cain-42-ksr-governed-memory-rsi

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

KSR line: recursive self-improvement over one governed memory across missions.

**38 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-ksr-governed-memory-rsi && cd cain-42-ksr-governed-memory-rsi
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 34 of 38 PASS, 1 FAIL, 0 PARTIAL, 1 UNSUPPORTED, 2 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `ksr25l-long-horizon-memory-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |
| `ksr25m-memory-retention-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |
| `ksr5b-self-written-witnesses-2026-12-01` | FAIL | verifier_exit_1 |
| `ksr7-open-ended-rsi-ascent-2026-12-01` | UNSUPPORTED | no_verifier |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`ksr34-open-ended-rsi-2026-12-03`](bundles/ksr34-open-ended-rsi-2026-12-03/) | OMEGA-000001681 | 2026-12-03 |
| [`ksr28-persistent-governed-memory-rsi-2026-12-02`](bundles/ksr28-persistent-governed-memory-rsi-2026-12-02/) | OMEGA-000001661 | 2026-12-02 |
| [`ksr25m-memory-retention-rsi-2026-12-02`](bundles/ksr25m-memory-retention-rsi-2026-12-02/) | OMEGA-000001658 | 2026-12-02 |
| [`ksr25l-long-horizon-memory-rsi-2026-12-02`](bundles/ksr25l-long-horizon-memory-rsi-2026-12-02/) | OMEGA-000001657 | 2026-12-02 |
| [`ksr25x-bridge-disjoint-audit-2026-12-02`](bundles/ksr25x-bridge-disjoint-audit-2026-12-02/) | OMEGA-000001655 | 2026-12-02 |
| [`ksr25-latent-subgoal-rsi-2026-12-02`](bundles/ksr25-latent-subgoal-rsi-2026-12-02/) | OMEGA-000001653 | 2026-12-02 |
| [`ksr24-unbounded-synthesis-rsi-2026-12-02`](bundles/ksr24-unbounded-synthesis-rsi-2026-12-02/) | OMEGA-000001647 | 2026-12-02 |
| [`ksr23-trinity-verified-rsi-2026-12-02`](bundles/ksr23-trinity-verified-rsi-2026-12-02/) | OMEGA-000001642 | 2026-12-02 |
| [`ksr21-supreme-meta-improver-2026-12-02`](bundles/ksr21-supreme-meta-improver-2026-12-02/) | OMEGA-000001639 | 2026-12-02 |
| [`ksr22-ultimate-rsi-evolution-2026-12-02`](bundles/ksr22-ultimate-rsi-evolution-2026-12-02/) | OMEGA-000001637 | 2026-12-02 |
| [`ksr20-governed-rsi-2026-12-02`](bundles/ksr20-governed-rsi-2026-12-02/) | OMEGA-000001636 | 2026-12-02 |
| [`ksr18-external-task-bank-2026-12-02`](bundles/ksr18-external-task-bank-2026-12-02/) | OMEGA-000001628 | 2026-12-02 |
| [`ksr17-meta-ast-rsi-2026-12-02`](bundles/ksr17-meta-ast-rsi-2026-12-02/) | OMEGA-000001627 | 2026-12-02 |
| [`ksr16-freeform-ast-rsi-2026-12-02`](bundles/ksr16-freeform-ast-rsi-2026-12-02/) | OMEGA-000001623 | 2026-12-02 |
| [`ksr15-unified-frontier-rsi-2026-12-02`](bundles/ksr15-unified-frontier-rsi-2026-12-02/) | OMEGA-000001622 | 2026-12-02 |
| [`ksr14-scale100-bounded-rsi-2026-12-02`](bundles/ksr14-scale100-bounded-rsi-2026-12-02/) | OMEGA-000001620 | 2026-12-02 |
| [`ksr13-true-bounded-rsi-2026-12-01`](bundles/ksr13-true-bounded-rsi-2026-12-01/) | OMEGA-000001618 | 2026-12-02 |
| [`ksr12-recursive-discovery-compounding-2026-12-01`](bundles/ksr12-recursive-discovery-compounding-2026-12-01/) | OMEGA-000001616 | 2026-12-01 |
| [`ksr9i-mismatch-control-2026-12-01`](bundles/ksr9i-mismatch-control-2026-12-01/) | OMEGA-000001614 | 2026-12-01 |
| [`ksr11-structural-rsi-breakthrough-2026-12-01`](bundles/ksr11-structural-rsi-breakthrough-2026-12-01/) | OMEGA-000001613 | 2026-12-01 |
| [`ksr9h-powered-calibration-2026-12-01`](bundles/ksr9h-powered-calibration-2026-12-01/) | OMEGA-000001612 | 2026-12-01 |
| [`ksr9g-calibrated-transfer-2026-12-01`](bundles/ksr9g-calibrated-transfer-2026-12-01/) | OMEGA-000001611 | 2026-12-01 |
| [`ksr14-ensemble-controlled-2026-12-01`](bundles/ksr14-ensemble-controlled-2026-12-01/) | OMEGA-000001610 | 2026-12-01 |
| [`ksr9f-shift-boundary-2026-12-01`](bundles/ksr9f-shift-boundary-2026-12-01/) | OMEGA-000001609 | 2026-12-01 |
| [`ksr11t-composition-aware-2026-12-01`](bundles/ksr11t-composition-aware-2026-12-01/) | OMEGA-000001608 | 2026-12-01 |
| [`ksr13-structural-selection-2026-12-02`](bundles/ksr13-structural-selection-2026-12-02/) | OMEGA-000001606 | 2026-12-01 |
| [`ksr9e-reuse-generation-2026-12-01`](bundles/ksr9e-reuse-generation-2026-12-01/) | OMEGA-000001605 | 2026-12-01 |
| [`ksr11s-structural-discovery-2026-12-01`](bundles/ksr11s-structural-discovery-2026-12-01/) | OMEGA-000001602 | 2026-12-01 |
| [`ksr8-supreme-trinity-agi-rsi-2026-12-01`](bundles/ksr8-supreme-trinity-agi-rsi-2026-12-01/) | OMEGA-000001601 | 2026-12-01 |
| [`ksr9d-gate-diagnostic-2026-12-01`](bundles/ksr9d-gate-diagnostic-2026-12-01/) | OMEGA-000001599 | 2026-12-01 |
| [`ksr7x-credit-assignment-2026-12-01`](bundles/ksr7x-credit-assignment-2026-12-01/) | OMEGA-000001590 | 2026-12-01 |
| [`ksr7-open-ended-rsi-ascent-2026-12-01`](bundles/ksr7-open-ended-rsi-ascent-2026-12-01/) | OMEGA-000001589 | 2026-12-01 |
| [`ksr5b-self-written-witnesses-2026-12-01`](bundles/ksr5b-self-written-witnesses-2026-12-01/) | OMEGA-000001585 | 2026-12-01 |
| [`ksr5-witness-provenance-audit-2026-12-01`](bundles/ksr5-witness-provenance-audit-2026-12-01/) | OMEGA-000001584 | 2026-12-01 |
| [`ksr4-live-llm-trinity-rsi-2026-12-01`](bundles/ksr4-live-llm-trinity-rsi-2026-12-01/) | OMEGA-000001581 | 2026-12-01 |
| [`ksr3-proofloop-falsework-keystone-rsi-2026-12-01`](bundles/ksr3-proofloop-falsework-keystone-rsi-2026-12-01/) | OMEGA-000001580 | 2026-12-01 |
| [`ksr2-keystone-supreme-rsi-evolution-2026-12-01`](bundles/ksr2-keystone-supreme-rsi-evolution-2026-12-01/) | OMEGA-000001576 | 2026-12-01 |
| [`ksr1-real-code-repair-process-2026-12-01`](bundles/ksr1-real-code-repair-process-2026-12-01/) | OMEGA-000001575 | 2026-12-01 |
