# EMG Muscle Synergy Analysis (NNMF)

![MATLAB](https://img.shields.io/badge/MATLAB-Signal%20Processing-blue)
![Research](https://img.shields.io/badge/Domain-Stroke%20Rehab-green)
![License](https://img.shields.io/badge/License-Research%20Use-lightgrey)

A MATLAB pipeline for processing lower-limb EMG signals and extracting muscle synergies in gait rehabilitation. Takes raw recordings from 7 leg muscles (listed below), filters them, and uses **Non-Negative Matrix Factorization (NNMF)** to identify the quantities and attributes of coordinated muscle patterns a patient uses.

> **Clinical Principle Guiding Our Hypothesis:** Generally, fewer synergies = more simplified motor control, often indicating greater stroke severity.

---

## Pipeline

```
Raw EMG → Filter & Clean → Ensemble Average (0-101) → Label Paretic (P) or Non-Paretic (NP) side → NNMF → Synergy Count
```

| Stage | What happens |
|-------|-------------|
| `Filter` | Bandpass (20–500 Hz) → Demean → Rectify → Envelope (10 Hz LP) → Normalize |
| `Screen` | Keeps only participants with valid, NaN-free EMG data |
| `Ensemble` | Resamples each stride to 101 points, averages across all strides |
| `Label` | Renames muscles as Paretic (`P`) or Non-Paretic (`NP`) based on affected side |
| `NNMF` | Decomposes 7-muscle matrix; finds minimum synergies for ≥ 90% VAF |

---

## Key Concepts

### NNMF decomposition

The EMG matrix **V** is decomposed into two smaller matrices:

```
V  ≈  W  ×  H
```

| Matrix | Name | Meaning |
|--------|------|---------|
| `V` | Input (101 × 7) | Ensemble-averaged EMG — time × muscles |
| `H` | Synergy timing | When each synergy fires during the gait cycle |
| `W` | Muscle weights | Which muscles contribute to each synergy |

### VAF threshold

Tests **1 → 7 synergies**. Records the first *m* where:

```
VAF = 100 × ( 1 - ‖V - W×H‖² / ‖V‖² )  >  90%
```

---

## Muscles tracked (per leg)

| Code | Muscle | Location |
|------|--------|----------|
| `VM` | Vastus Medialis | Inner quad |
| `RF` | Rectus Femoris | Mid quad |
| `BF` | Biceps Femoris | Hamstring |
| `ST` | Semitendinosus | Hamstring |
| `TA` | Tibialis Anterior | Shin |
| `SO` | Soleus | Deep calf |
| `LG` | Lateral Gastrocnemius | Outer calf |

Labels are prefixed with `P` (paretic) or `NP` (non-paretic) — e.g., `PRF`, `NPTA`.

---

## Requirements

- MATLAB with Signal Processing Toolbox
- Custom `Lowpass()` function
- Data structured as `Data.(participantID).(condition).EMG`

---

## Output

Results stored in `NNMFresults.(condition).(participant).Paretic`:

| Field | Contents |
|-------|----------|
| `weightL{m}` | Synergy timing matrix W for m synergies |
| `activL{m}` | Muscle activation matrix H for m synergies |
| `VAF{m}` | Variance accounted for at m synergies |
| `optimalP` | First m where VAF > 90% |

---

## Output Map

<img width="832" height="530" alt="Screenshot 2026-04-21 at 2 39 54 PM" src="https://github.com/user-attachments/assets/94d38ec0-8511-4f08-8480-0281f2b29eee" /> 
