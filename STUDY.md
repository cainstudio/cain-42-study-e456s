# e456s-organism-scheduler-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The organism scheduler: the colony learns which agent to trust for which family.

| | |
|---|---|
| OMEGA seal | OMEGA-000000726 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T12:46:11Z |
| Merkle root | `110a5618fec927b4bc83bb4644d24e725c497ecb9570016ea27fbbb44be83a38` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **ORGANISM_SCHEDULER_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e456s-organism-scheduler-2026-11-28/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `OSCH_ACCEPTANCE_REGISTRY.json`
- `OSCH_DEVIATIONS.json`
- `OSCH_EXTERNAL_REVIEW_STATUS.json`
- `OSCH_FINAL_REPORT.md`
- `OSCH_LIMITATIONS.md`
- `OSCH_MANIFEST.json`
- `OSCH_NEXT_PLAN.md`
- `OSCH_OMEGA_SEAL.json`
- `OSCH_PILOT.json`
- `OSCH_PREREGISTRATION.json`
- `OSCH_PREREGISTRATION_FREEZE.json`
- `OSCH_PUBKEY.pem`
- `OSCH_PUBLIC_SUMMARY.md`
- `OSCH_ROWS.json`
- `OSCH_RUN_REPORT.json`
- `OSCH_SIGNED_BODY.json`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_osch_offline.py`
