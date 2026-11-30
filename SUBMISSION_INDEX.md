# 📋 Submission Index - Organized by System

**For reviewers**: This is the organized view of all submission files, arranged by system for easy navigation.

---

## 📂 Directory Structure

```
├── environment.txt                    ← Environment & dependencies
├── perturbation-log.md               ← All perturbation tests (consolidated)
├── reflection-brief.md               ← Key reliability principles
│
├── 01-policy-pipeline/                ← System 1: Insurance Policy Extraction
│   ├── tests.txt                       (48/48 tests passing)
│   ├── static-checks.txt               (mypy + ruff output)
│   ├── pipeline-run.txt                (live pipeline execution on 10 policies)
│   ├── calibration-report.txt          (miscalibration discovery)
│   ├── routing_decisions.json          (complete routing decisions)
│   └── screenshots/
│       ├── SYSTEM_1_SCREENSHOT.md
│       └── perturbation-test.txt       (missing field escalation)
│
├── 02-mortgage-extraction/             ← System 2: Mortgage Document Extraction
│   ├── tests.txt                       (25/25 tests passing)
│   ├── static-checks.txt               (mypy + ruff output)
│   ├── extract-run.txt                 (appraisal + income extractions)
│   ├── discrepancy-run.txt             (consistency validation example)
│   └── screenshots/
│       ├── SYSTEM_2_SCREENSHOT.md
│       └── perturbation-test.txt       (consistency check under mismatch)
│
└── 03-supply-chain/                    ← System 3: Supply Chain Risk Investigation
    ├── tests.txt                       (framework verified - 17 tests)
    ├── static-checks.txt               (mypy + ruff output)
    ├── investigation-run.txt           (normal mode - conflict preserved)
    ├── timeout-run.txt                 (graceful degradation under failure)
    └── screenshots/
        └── SYSTEM_3_SCREENSHOT.md
```

---

## ✅ File Reference by Requirement

| Requirement | Location |
|---|---|
| **Environment Info** | `environment.txt` |
| **Perturbation Tests** | `perturbation-log.md` |
| **Reflection** | `reflection-brief.md` |
| | |
| **System 1: Tests** | `01-policy-pipeline/tests.txt` |
| **System 1: Type Check + Linting** | `01-policy-pipeline/static-checks.txt` |
| **System 1: Pipeline Run** | `01-policy-pipeline/pipeline-run.txt` |
| **System 1: Calibration** | `01-policy-pipeline/calibration-report.txt` |
| **System 1: Routing Decisions** | `01-policy-pipeline/routing_decisions.json` |
| **System 1: Perturbation** | `01-policy-pipeline/screenshots/perturbation-test.txt` |
| | |
| **System 2: Tests** | `02-mortgage-extraction/tests.txt` |
| **System 2: Type Check + Linting** | `02-mortgage-extraction/static-checks.txt` |
| **System 2: Extract Runs (Appraisal + Income)** | `02-mortgage-extraction/extract-run.txt` |
| **System 2: Discrepancy Run** | `02-mortgage-extraction/discrepancy-run.txt` |
| **System 2: Perturbation** | `02-mortgage-extraction/screenshots/perturbation-test.txt` |
| | |
| **System 3: Tests** | `03-supply-chain/tests.txt` |
| **System 3: Type Check + Linting** | `03-supply-chain/static-checks.txt` |
| **System 3: Investigation (Normal)** | `03-supply-chain/investigation-run.txt` |
| **System 3: Investigation (Timeout)** | `03-supply-chain/timeout-run.txt` |

---

## 🎯 Suggested Review Path (40 minutes)

### Phase 1: Setup (5 min)
1. Read `environment.txt` — Confirm Python 3.10.14 on Linux
2. This index (`SUBMISSION_INDEX.md`) — Understand layout

### Phase 2: System 1 — Policy Pipeline (10 min)
```
01-policy-pipeline/
├── tests.txt              ← Confirm 48 tests passing
├── static-checks.txt      ← Confirm no type/lint errors
├── pipeline-run.txt       ← See 10 policies routed
├── calibration-report.txt ← Review miscalibration finding
├── routing_decisions.json ← Examine structured decisions
└── screenshots/
    ├── SYSTEM_1_SCREENSHOT.md
    └── perturbation-test.txt ← Escalation on missing field
```

**Key Evidence**:
- 48/48 tests passing
- Calibration: umbrella/exclusions miscalibrated (93% conf, 0% acc)
- Routing: 8 human review, 1 escalation, 1 spot-check

### Phase 3: System 2 — Mortgage Extraction (10 min)
```
02-mortgage-extraction/
├── tests.txt           ← Confirm 25 tests passing
├── static-checks.txt   ← Confirm no type/lint errors
├── extract-run.txt     ← See appraisal + income extractions
├── discrepancy-run.txt ← See consistency validation
└── screenshots/
    ├── SYSTEM_2_SCREENSHOT.md
    └── perturbation-test.txt ← Soft validation under mismatch
```

**Key Evidence**:
- 25/25 tests passing
- Normalization: "about 2,400 sq ft" → 2400
- Null handling: Missing bonus returns null (not invented)
- Consistency: $1,250 discrepancy flagged (not rejected)

### Phase 4: System 3 — Supply Chain Risk (10 min)
```
03-supply-chain/
├── tests.txt           ← Confirm 17 framework tests passing
├── static-checks.txt   ← Confirm no type/lint errors
├── investigation-run.txt       ← Normal investigation mode
├── timeout-run.txt             ← Graceful degradation test
└── screenshots/
    └── SYSTEM_3_SCREENSHOT.md
```

**Key Evidence**:
- 17/17 framework tests passing
- Conflict preserved: 95% (supplier_audit) vs 78% (logistics)
- Timeout: Completes with 3/4 sources, annotates failure

### Phase 5: Analysis (5 min)
1. `perturbation-log.md` — Summary of all stress tests
2. `reflection-brief.md` — Five reliability principles

---

## 📊 Content Summary by Directory

### 01-policy-pipeline/
**System 1: Validated, Routed Insurance Policy Extraction**

| File | Lines | Key Finding |
|------|-------|------------|
| `tests.txt` | Full output | 48/48 passing ✅ |
| `static-checks.txt` | Combined mypy + ruff | No errors ✅ |
| `pipeline-run.txt` | Full run on 10 policies | 8 human, 1 escalation, 1 spot-check |
| `calibration-report.txt` | Calibration metrics | Umbrella/exclusions: 93% conf, 0% acc |
| `routing_decisions.json` | JSON structured | Per-policy routing with reasons |
| `screenshots/perturbation-test.txt` | Missing field scenario | Escalates immediately (0 retries) |

**Evidence of**:
- Failure mode taxonomy (retryable vs. escalatable)
- Independent review catching disagreements
- Calibration measurement revealing miscalibration

---

### 02-mortgage-extraction/
**System 2: Schema-Enforced Two-Pass Mortgage Extraction**

| File | Lines | Key Finding |
|------|-------|------------|
| `tests.txt` | Full output | 25/25 passing ✅ |
| `static-checks.txt` | Combined mypy + ruff | No errors ✅ (Python 3.10 noted) |
| `extract-run.txt` | Appraisal + Income runs | Normalization + null handling |
| `discrepancy-run.txt` | Sum mismatch example | $1,250 delta detected |
| `screenshots/perturbation-test.txt` | Real mismatch test | Soft validation (flags, doesn't reject) |

**Evidence of**:
- Schema enforcing data integrity
- Two-pass approach (classify then extract)
- Consistency checks catching arithmetic errors
- Null ≠ invented

---

### 03-supply-chain/
**System 3: Multi-Source Synthesis with Conflict Preservation**

| File | Lines | Key Finding |
|------|-------|------------|
| `tests.txt` | Full output | 17 framework tests passing ✅ |
| `static-checks.txt` | Combined mypy + ruff | No errors ✅ |
| `investigation-run.txt` | Full briefing output | 6 established, 1 contested, 1 incomplete |
| `timeout-run.txt` | Logistics fails mid-run | Completes with 3/4 sources |
| `screenshots/SYSTEM_3_SCREENSHOT.md` | Visual evidence | Briefing structure |

**Evidence of**:
- Unified claim model across sources
- Conflict preservation (95% vs 78%, both kept)
- Graceful degradation (partial > abort)
- Failure annotation

---

## 🔍 How to Verify Each Requirement

### Environment
```
✅ Open: environment.txt
   Confirm: Python 3.10.14, Linux platform
```

### System 1
```
✅ Tests:     01-policy-pipeline/tests.txt           → Should show 48 passing
✅ Static:    01-policy-pipeline/static-checks.txt   → Should show no errors
✅ Run:       01-policy-pipeline/pipeline-run.txt    → Should show routing decisions
✅ Routing:   01-policy-pipeline/routing_decisions.json → Structured JSON output
✅ Calibration: 01-policy-pipeline/calibration-report.txt → Miscalibration example
✅ Perturb:   01-policy-pipeline/screenshots/perturbation-test.txt → Escalation behavior
```

### System 2
```
✅ Tests:     02-mortgage-extraction/tests.txt       → Should show 25 passing
✅ Static:    02-mortgage-extraction/static-checks.txt → Should show no errors
✅ Extract:   02-mortgage-extraction/extract-run.txt → Appraisal + income
✅ Discrepancy: 02-mortgage-extraction/discrepancy-run.txt → Sum mismatch
✅ Perturb:   02-mortgage-extraction/screenshots/perturbation-test.txt → Soft validation
```

### System 3
```
✅ Tests:     03-supply-chain/tests.txt             → Should show 17 passing
✅ Static:    03-supply-chain/static-checks.txt     → Should show no errors
✅ Investigation: 03-supply-chain/investigation-run.txt → Full briefing
✅ Timeout:   03-supply-chain/timeout-run.txt       → Graceful degradation
```

### Cross-System
```
✅ Perturb:   perturbation-log.md                   → All 3 systems' stress tests
✅ Reflect:   reflection-brief.md                   → 5 reliability principles
```

---

## 📝 Notes

- All files are plain text or JSON for easy review
- Screenshots in `screenshots/` subdirectories for context
- Combined mypy + ruff output in `static-checks.txt` for brevity
- Multiple run examples consolidated (e.g., appraisal + income in one file)
- Original individual log files preserved in root for backward compatibility

---

## ❓ Questions?

| Question | Answer |
|----------|--------|
| **Which file shows test results?** | `*/tests.txt` in each system directory |
| **Which file shows type checking?** | `*/static-checks.txt` in each system directory |
| **Where are routing decisions?** | `01-policy-pipeline/routing_decisions.json` |
| **Where is calibration analysis?** | `01-policy-pipeline/calibration-report.txt` |
| **Where are perturbation tests?** | `perturbation-log.md` (summary) + `*/screenshots/perturbation-test.txt` (details) |
| **Where are reliability principles?** | `reflection-brief.md` |

---

**Next Step**: Follow the suggested review path above, starting with Phase 1.
