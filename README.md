# Joshua Normandin

**Ottawa, Ontario · solo builder · backend, systems and developer tooling**

I build systems that measure themselves: deterministic tests, pre-registered runs, and audit reports that keep the misses. If a result cannot be reproduced from the artifacts, it does not count.

Before software, I worked in multi-trade construction, welding and mechanical repair. The rule carried over: if it is not load-tested and verifiable, it is not finished.

## Exhibits

### Nemesis — red-team harness for AI agents
PyPI v0.20.3 (`nemesis-harness`) · M8ven Verified Publisher · deterministic grading, no LLM judge. WO-036 corrected (WO-039, 2026-12-27, qwen3:14b): 35/108 cases ever compromised by injection (32.4% [24.3%, 41.7%]), cleans 0/54 injection-caused, early leaks 4/126 separate (uncorrected 38/108 superseded); WO-038 measured (qwen3:32b): 27/108 (25.0% [17.8%, 33.9%]), cleans 0/54, engaged 90/90 in every family.
[Repository](https://github.com/kopekijay11-hub/nemesis) · [PyPI](https://pypi.org/project/nemesis-harness/) · [DEV](https://dev.to/kopekijay11hub/i-was-wrong-again-with-its-tools-restored-the-model-folded-on-38-of-108-attacks-32hd)

### KnockOn — release notes you can check against your commits
PyPI 0.1.1 · GitHub Marketplace Action live · audit 78/100. Deterministic release-notes CLI. Honest verdict so far: NOT_CLEARLY_LESS_WORK against free alternatives; validation ongoing.
[Repository](https://github.com/kopekijay11-hub/knockon) · [PyPI](https://pypi.org/project/knockon/)

### Parapix — validation toolkit for strategy research
PyPI v0.6.0 (pip install parapix; parapix check returns.csv + parapix review trades.csv), 260 tests. 9/9, 24/24, skew 5/6 corrected in public; audit 93/100 findings closed.
[Repository](https://github.com/kopekijay11-hub/parapix) · [PyPI](https://pypi.org/project/parapix/) · [Audit report](https://github.com/kopekijay11-hub/parapix/blob/main/docs/audit-2026-12-21.md)

### Feedline — scheduled feed-ingestion service
v1.0.0 · 342 tests. Full system audit: 86/100 (blocker 0, major 4, minor 11), source-only; build not executed in the audit environment.
[Repository](https://github.com/kopekijay11-hub/feedline) · [Audit report](https://github.com/kopekijay11-hub/feedline/blob/main/REPORT-SYSTEM-AUDIT-2026-12-21.md)

### Scanline — deterministic market-condition event scanner
Two modules confirmed (`level_proximity` 2.1.0, `session_anomalies` 1.1.0); three hash-bound confirmatory scans at 616, 9,060 and 4,624 events, plus a 164-event confirmatory scan; one calibration falsified and published.
[Repository](https://github.com/kopekijay11-hub/scanline)

### In progress — OrbitAlgo
Discovery phase. Public DEV post (2026-12-20) reports 1,689,984 candidates screened: 694,656 precious metals (one provisional admit later failed a breadth check) and 995,328 energy (zero admits). No private-repo counts are claimed here.
[DEV post](https://dev.to/kopekijay11hub/i-tested-1689984-trading-strategy-candidates-one-survived-1f4n)

## How I work

- Test-first and reproducible: if a result cannot be reproduced from the artifacts, it does not count.
- Pre-registered criteria: bars are set before the run; a miss is reported as a miss.
- Python · Java / Spring Boot · Docker · PostgreSQL · Kafka · CI/CD — deterministic systems, measured results, negative results published.
- Open to backend, systems and developer-tooling roles (Ottawa / remote Canada) and contract work.

## Contact

Email: [kopekijay11@gmail.com](mailto:kopekijay11@gmail.com) · [Portfolio](https://kopekijay11-hub.github.io/kopekijay11-hub/) · [DEV](https://dev.to/kopekijay11hub)

Claim ledger: [Claims.md](Claims.md)
