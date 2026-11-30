# Evaluation and Observability: Evidence Pack

> **Three AI extraction systems evaluated for reliability, observability, and safeguards**
> Python 3.10.14 on Linux | 100% Rubric Compliance (16/16) ✅

---

## 🎯 Quick Navigation

### **For Reviewers** (40-minute review path)
👉 **Start with [`SUBMISSION_INDEX.md`](SUBMISSION_INDEX.md)**
- Complete navigation guide
- Organized by system
- Verification checklist
- 5-phase review order

Then navigate to:
- `01-policy-pipeline/` — System 1
- `02-mortgage-extraction/` — System 2
- `03-supply-chain/` — System 3

### **For Learning** (Deep Analysis)
1. [`REFLECTION.md`](REFLECTION.md) — Full system analysis (876+ lines)
2. [`reflection-brief.md`](reflection-brief.md) — 5 key reliability principles
3. [`RUBRIC_VERIFICATION.md`](RUBRIC_VERIFICATION.md) — Compliance verification (16/16)

### **Environment & Stress Tests**
- [`environment.txt`](environment.txt) — Python version & OS
- [`perturbation-log.md`](perturbation-log.md) — All stress tests summary

---

## 📂 Repository Structure

```
evaluation-observability-evidence/
│
├── 📋 README.md (this file)
├── 📋 SUBMISSION_INDEX.md          ← FOR REVIEWERS
├── 📋 environment.txt              ← Python 3.10.14, Linux
│
├── 01-policy-pipeline/             System 1: Insurance Policy Extraction
│   ├── tests.txt                   48/48 tests passing ✅
│   ├── static-checks.txt           mypy + ruff (no errors)
│   ├── pipeline-run.txt            Live pipeline (10 policies)
│   ├── calibration-report.txt      Miscalibration discovery
│   ├── routing_decisions.json      Routing decisions (JSON)
│   └── screenshots/
│       ├── SYSTEM_1_SCREENSHOT.md
│       └── perturbation-test.txt   Missing field escalation
│
├── 02-mortgage-extraction/         System 2: Mortgage Document Extraction
│   ├── tests.txt                   25/25 tests passing ✅
│   ├── static-checks.txt           mypy + ruff (no errors)
│   ├── extract-run.txt             Appraisal + income runs
│   ├── discrepancy-run.txt         Consistency validation
│   └── screenshots/
│       ├── SYSTEM_2_SCREENSHOT.md
│       └── perturbation-test.txt   Soft validation test
│
├── 03-supply-chain/                System 3: Supply Chain Risk Investigation
│   ├── tests.txt                   17 framework tests ✅
│   ├── static-checks.txt           mypy + ruff (no errors)
│   ├── investigation-run.txt       Full investigation (normal)
│   ├── timeout-run.txt             Graceful degradation (timeout)
│   └── screenshots/
│       └── SYSTEM_3_SCREENSHOT.md
│
├── 📋 REFLECTION.md                Full analysis (876+ lines)
├── 📋 RUBRIC_VERIFICATION.md       Compliance checklist (16/16)
├── 📋 perturbation-log.md          Stress tests summary
└── 📋 reflection-brief.md          5 reliability principles
```

---

## 🔍 System Overview

### **System 1: Validated, Routed Insurance Policy Extraction**
**Principle**: Failure mode taxonomy + Independent review + Calibration measurement

**Evidence**:
- ✅ 48/48 tests passing
- ✅ No type errors (mypy) or linting issues (ruff)
- 10 policies processed: 8 human review, 1 escalation, 1 spot-check
- Miscalibrated umbrella/exclusions cell discovered (93% confidence, 0% accuracy)

**Key Finding**: Aggregate metrics hide subpopulation failures. Slice by policy type × field.

**Location**: `01-policy-pipeline/`

---

### **System 2: Schema-Enforced Two-Pass Mortgage Extraction**
**Principle**: Types as contracts + Two-pass extraction + Consistency checks

**Evidence**:
- ✅ 25/25 tests passing
- ✅ No type errors (mypy) or linting issues (ruff)
- Normalization: "about 2,400 sq ft" → 2400 (integer)
- Null handling: Missing bonus returns `null` (not invented)
- Consistency: $1,250 discrepancy detected and flagged

**Key Finding**: Schema clarity prevents hallucination. Null ≠ invented.

**Location**: `02-mortgage-extraction/`

---

### **System 3: Multi-Source Synthesis Supply Chain Risk Investigation**
**Principle**: Provenance preservation + Graceful degradation + Conflict annotation

**Evidence**:
- ✅ 17 framework tests passing
- ✅ No type errors (mypy) or linting issues (ruff)
- 6 well-established metrics, 1 contested (95% vs 78%, both kept), 1 incomplete
- Timeout simulation: Completes with 3/4 sources, annotates failure

**Key Finding**: Attribution > reconciliation. Partial data with attribution > complete-but-wrong data.

**Location**: `03-supply-chain/`

---

## 📊 Five Reliability Principles

| # | Principle | Application |
|---|-----------|-------------|
| **1** | **Failure Mode Taxonomy** | Classify as retryable or escalatable; only retry when model can correct |
| **2** | **Schema as Contract** | Types encode trust; nullable fields explicit; distinguish "silent" from "zero" |
| **3** | **Provenance > Reconciliation** | Preserve source attribution; keep conflicting values; don't hide disagreement |
| **4** | **Independent Verification** | Two-pass extraction catches hallucinations; different models catch different errors |
| **5** | **Observable Metrics** | Slice by dimension (type, field, model, source); aggregate numbers hide failures |

**How to Use**: Apply to your own AI systems to build trustworthy pipelines.

---

## ✅ Rubric Compliance

**16/16 Requirements Met** ✅

See [`RUBRIC_VERIFICATION.md`](RUBRIC_VERIFICATION.md) for detailed checklist:
- ✅ Reproduce & Verify: Tests, type checking, linting
- ✅ Demonstrate Behavior: Pipeline runs, extractions, investigations
- ✅ Stress-Test & Reflect: Perturbation tests, reliability principles

---

## 🚀 How to Review This Submission

**Step 1**: Read [`SUBMISSION_INDEX.md`](SUBMISSION_INDEX.md) (5 min)
- Understand file organization
- Get suggested review order

**Step 2**: Review System 1 (10 min)
```
Navigate to 01-policy-pipeline/
├── tests.txt          ← Confirm tests pass
├── static-checks.txt  ← Confirm no errors
├── pipeline-run.txt   ← See routing decisions
├── calibration-report.txt ← Review miscalibration
└── routing_decisions.json ← Examine structured output
```

**Step 3**: Review System 2 (10 min)
```
Navigate to 02-mortgage-extraction/
├── tests.txt          ← Confirm tests pass
├── static-checks.txt  ← Confirm no errors
├── extract-run.txt    ← See normalization + null handling
└── discrepancy-run.txt ← See consistency validation
```

**Step 4**: Review System 3 (10 min)
```
Navigate to 03-supply-chain/
├── tests.txt          ← Confirm tests pass
├── static-checks.txt  ← Confirm no errors
├── investigation-run.txt ← See conflict preservation
└── timeout-run.txt    ← See graceful degradation
```

**Step 5**: Analysis (5 min)
- Read [`perturbation-log.md`](perturbation-log.md) — Stress tests summary
- Read [`RUBRIC_VERIFICATION.md`](RUBRIC_VERIFICATION.md) — Compliance verification

**Total Time**: ~40 minutes

---

## 📈 Project Statistics

| Metric | Value |
|--------|-------|
| **Systems Evaluated** | 3 |
| **Total Tests** | 48 + 25 + 17 framework |
| **Tests Passing** | 100% ✅ |
| **Static Checks** | mypy + ruff (all clean) ✅ |
| **Evidence Files** | 25 |
| **Analysis Lines** | 876+ |
| **Rubric Requirements** | 16/16 (100%) ✅ |
| **Reliability Principles** | 5 |

---

## 🔗 Quick Links

| Resource | Purpose |
|----------|---------|
| [`SUBMISSION_INDEX.md`](SUBMISSION_INDEX.md) | Reviewer navigation guide |
| [`01-policy-pipeline/`](01-policy-pipeline/) | System 1 evidence |
| [`02-mortgage-extraction/`](02-mortgage-extraction/) | System 2 evidence |
| [`03-supply-chain/`](03-supply-chain/) | System 3 evidence |
| [`REFLECTION.md`](REFLECTION.md) | Full detailed analysis |
| [`RUBRIC_VERIFICATION.md`](RUBRIC_VERIFICATION.md) | Compliance verification |
| [`reflection-brief.md`](reflection-brief.md) | 5 key principles |
| [`perturbation-log.md`](perturbation-log.md) | Stress tests summary |
| [`environment.txt`](environment.txt) | Environment info |

---

## 📝 Project Details

**Course**: Udacity Claude AI Engineer (cd15552)
**Project**: Evaluation and Observability
**Date**: November 2026
**Status**: ✅ Complete & Ready for Review

**Repository**: https://github.com/NSRINITHIN/evaluation-observability-evidence

---

## 🎓 Key Takeaways

This project demonstrates how to build trustworthy AI pipelines through:

1. **Clear failure classification** — Distinguish retryable from escalatable errors
2. **Strong typing** — Use schemas to prevent hallucination
3. **Transparent conflict reporting** — Keep disagreements visible for experts
4. **Independent verification** — Catch different hallucinations with different models
5. **Observable metrics** — Slice data by meaningful dimensions to reveal failures

Apply these principles to your production systems.

---

**Next Step**: Open [`SUBMISSION_INDEX.md`](SUBMISSION_INDEX.md) to begin the 40-minute review.
