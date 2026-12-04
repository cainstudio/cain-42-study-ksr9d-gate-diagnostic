# ksr9d-gate-diagnostic-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001599 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:19:31Z |
| Merkle root | `4997ba4842c52e891ab07730583fc1c24a6f8e0ad71408275221da7c515a9219` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **GATE_NOT_UNDERPOWERED_SEARCH_IS_BOTTLENECK** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9d-gate-diagnostic-2026-12-01/`.

## Contents

- `KSR9D_DIAGNOSIS.json`
- `KSR9D_HYPOTHESES.json`
- `KSR9D_NEXT_BOTTLENECK.md`
- `KSR9D_REPORT.json`
- `KSR9D_REPORT.md`
- `KSR9D_SOURCE_ROWS.json`
- `KSR9D_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9d_offline.py`
