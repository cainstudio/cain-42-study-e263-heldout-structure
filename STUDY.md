# e263-heldout-structure-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000213 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T12:36:04Z |
| Merkle root | `836a62f3ad39c097704d28870dcfdfe9ed0a1529fd56017b208208417d8bb766` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **HELD_OUT_STRUCTURE_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e263-heldout-structure-2026-11-25/`.

## Contents

- `E263_ACCEPTANCE_REGISTRY.json`
- `E263_EXTERNAL_REVIEW_STATUS.json`
- `E263_FINAL_REPORT.md`
- `E263_LIMITATIONS.md`
- `E263_MANIFEST.json`
- `E263_NEXT_RESEARCH_PLAN.md`
- `E263_OMEGA_SEAL.json`
- `E263_PREREGISTRATION.json`
- `E263_PREREGISTRATION_FREEZE.json`
- `E263_PUBLIC_SUMMARY.md`
- `E263_RUN_REPORT.json`
- `E263_SALT_REVEALED.json`
- `E263_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e263_offline.py`
