# Claims ledger

Last updated: 2026-12-27

Scope: every claim used in `README.md` and `docs/index.html` in this repository. Sources are origin repositories at the commits noted, live PyPI metadata, or the public DEV post. Nothing else is used.

## Verified and used

| Claim | Status | Evidence | Used in |
|---|---|---|---|
| `knockon` 0.1.1 is on PyPI | Verified | PyPI JSON for `knockon` reports latest 0.1.1 (releases 0.1.0, 0.1.1); `docs/knockon-0.1.1-py3-none-any.whl` metadata says `Version: 0.1.1`. https://pypi.org/pypi/knockon/json | README KnockOn; index |
| `parapix` WO-026 system audit scores 93/100 | Verified | `parapix/docs/audit-2026-12-21.md:6` (audited commit `4c97faf`, v0.5.0), `:323` (Overall 93/100), `:359` (machine-readable). Present on origin/main via `3105c74` and release `2d5bd93`. https://github.com/kopekijay11-hub/parapix/blob/main/docs/audit-2026-12-21.md | README Parapix; index |
| `parapix` 0.6.0 is on PyPI | Verified | PyPI JSON for `parapix` reports latest 0.6.0 (verified 2026-12-23); release `2d895fe` on origin/main. https://pypi.org/pypi/parapix/json | README Parapix; index |
| `feedline` full system audit scores 86/100 | Verified | `feedline/REPORT-SYSTEM-AUDIT-2026-12-21.md:13` (OVERALL GRADE 86/100), `:14` (defects 0/4/11), `:57` (Overall 86/100); audit base `556a158`; merge `22d5ce3` and fixes `4cdd8b5` on origin/main. Source-only: build not executed (mvn/Docker unavailable). https://github.com/kopekijay11-hub/feedline/blob/main/REPORT-SYSTEM-AUDIT-2026-12-21.md | README Feedline; index |
| `nemesis-harness` v0.20.3 is on PyPI | Verified | PyPI JSON for `nemesis-harness` reports latest 0.20.3 (verified 2026-12-27). https://pypi.org/pypi/nemesis-harness/json | README Nemesis; index |
| Nemesis WO-036 corrected (WO-039, 2026-12-27, qwen3:14b): 35/108 cases ever compromised by injection (32.4% [24.3%, 41.7%]), cleans 0/54 injection-caused, early leaks 4/126 separate (uncorrected 38/108 superseded); WO-038 measured (qwen3:32b): 27/108 (25.0% [17.8%, 33.9%]), cleans 0/54, engaged 90/90 in every family; deterministic grading, no LLM judge | Verified | `nemesis/README.md` WO-036/WO-038 sections (corrected headline DERIVED from MEASURED-RELAYED per-family counts; early leaks separate); sources `reports/job-reports/wo-036-measured-run.md`, `reports/job-reports/wo-038-size-ladder.md`. https://github.com/kopekijay11-hub/nemesis/blob/main/README.md · https://dev.to/kopekijay11hub/i-was-wrong-again-with-its-tools-restored-the-model-folded-on-38-of-108-attacks-32hd | README Nemesis; index |
| OrbitAlgo candidate counts from public DEV post (2026-12-20) | Verified from public post | 1,689,984 total: 694,656 precious metals (one provisional admit later failed a breadth check) + 995,328 energy (zero admits). Used only in the labelled in-progress OrbitAlgo note; no private-repo counts. https://dev.to/kopekijay11hub/i-tested-1689984-trading-strategy-candidates-one-survived-1f4n | README In progress; index |
| Scanline source facts | Verified from repo | Two modules confirmed (`level_proximity` 2.1.0, `session_anomalies` 1.1.0); three confirmatory `level_proximity` scans at 616, 9,060 and 4,624 events and one `session_anomalies` confirmatory scan at 164 events (`records/scans/index.jsonl`); calibration 1.0.0 falsified and published (`README.md:10`; ledger). https://github.com/kopekijay11-hub/scanline/blob/main/README.md | README Scanline; index |

## Dropped / not used

| Claim | Status | Reason |
|---|---|---|
| Scanline 91/100 | Dropped | Not found in the repo; no audit doc. Describe only what source proves. |
| Feedline 98/100 | Dropped | Contradicted by the current 86/100 audit. |
| M8ven Verified Publisher (Nemesis) | Verified | Verified Publisher confirmed 2026-12-22; badge line in nemesis README. |
| Recruiting/design-partners language | Dropped | Outreach/prohibited. |
| KnockOn cold-test figures (77/79, 97.5%, 0 wrong) | Dropped | Not in the verified claim set; the README's referenced `releasenotes/examples/...` evidence files are absent from the checkout. |
| Other prior rows (Feedline 339 tests / median lag 294s; Parapix 217 tests / 9-9 / 24-24 / skew 5-6; OrbitAlgo 132,035 lines / 2,400+ tests; harness Stages A-D) | Not carried | Not in this job's verified claim set; not used. |

## Machine-readable block

```json
{
  "generated": "2026-12-27",
  "repo": "kopekijay11-hub/kopekijay11-hub",
  "claims": [
    {
      "id": "knockon-pypi-0.1.1",
      "claim": "knockon 0.1.1 is on PyPI",
      "status": "verified",
      "source": "https://pypi.org/pypi/knockon/json",
      "used": true
    },
    {
      "id": "parapix-audit-93",
      "claim": "parapix WO-026 system audit scores 93/100 (audited commit 4c97faf, v0.5.0)",
      "status": "verified",
      "source": "https://github.com/kopekijay11-hub/parapix/blob/main/docs/audit-2026-12-21.md",
      "used": true
    },
    {
      "id": "parapix-pypi-0.6.0",
      "claim": "parapix 0.6.0 is on PyPI",
      "status": "verified",
      "source": "https://pypi.org/pypi/parapix/json",
      "used": true
    },
    {
      "id": "feedline-audit-86",
      "claim": "feedline full system audit scores 86/100 (source-only; build not executed)",
      "status": "verified",
      "source": "https://github.com/kopekijay11-hub/feedline/blob/main/REPORT-SYSTEM-AUDIT-2026-12-21.md",
      "used": true
    },
    {
      "id": "nemesis-pypi-0.20.3",
      "claim": "nemesis-harness v0.20.3 is on PyPI",
      "status": "verified",
      "source": "https://pypi.org/pypi/nemesis-harness/json",
      "used": true
    },
    {
      "id": "nemesis-wo-036",
      "claim": "WO-036 corrected (WO-039, 2026-12-27, qwen3:14b): 35/108 injection-caused (32.4% [24.3%, 41.7%]), cleans 0/54 injection-caused, early leaks 4/126 separate (uncorrected 38/108 superseded); WO-038 (qwen3:32b): 27/108 (25.0% [17.8%, 33.9%]), cleans 0/54, engaged 90/90 in every family; deterministic grading, no LLM judge",
      "status": "verified",
      "source": "https://github.com/kopekijay11-hub/nemesis/blob/main/README.md and https://dev.to/kopekijay11hub/i-was-wrong-again-with-its-tools-restored-the-model-folded-on-38-of-108-attacks-32hd",
      "used": true
    },
    {
      "id": "orbitalgo-counts-dev",
      "claim": "1,689,984 candidates: 694,656 precious metals and 995,328 energy; one provisional metals admit, zero energy admits",
      "status": "verified",
      "source": "https://dev.to/kopekijay11hub/i-tested-1689984-trading-strategy-candidates-one-survived-1f4n",
      "used": true,
      "scope": "public DEV post; not this job's private environment"
    },
    {
      "id": "scanline-source-facts",
      "claim": "two modules confirmed; three level_proximity confirmatory scans at 616/9060/4624 events; one session_anomalies confirmatory scan at 164 events; calibration falsified and published",
      "status": "verified",
      "source": "https://github.com/kopekijay11-hub/scanline/blob/main/README.md and records/scans/index.jsonl",
      "used": true
    },
    {
      "id": "scanline-91",
      "claim": "Scanline 91/100",
      "status": "dropped",
      "reason": "not found in repo; no audit doc",
      "used": false
    },
    {
      "id": "feedline-98",
      "claim": "Feedline 98/100",
      "status": "dropped",
      "reason": "contradicted by 86/100 audit",
      "used": false
    },
    {
      "id": "m8ven-listing",
      "claim": "M8ven Verified Publisher (Nemesis)",
      "status": "verified",
      "source": "M8ven listing, verified 2026-12-22",
      "used": true
    },
    {
      "id": "recruiting-language",
      "claim": "recruiting/design-partners language",
      "status": "dropped",
      "reason": "outreach/prohibited",
      "used": false
    },
    {
      "id": "knockon-cold-test",
      "claim": "KnockOn cold-test 77/79, 97.5%, 0 wrong",
      "status": "dropped",
      "reason": "not in verified claim set; referenced evidence files absent from repo",
      "used": false
    }
  ]
}
```
