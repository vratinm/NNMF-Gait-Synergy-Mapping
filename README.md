# EMG Muscle Synergy Analysis (NNMF)

![MATLAB](https://img.shields.io/badge/MATLAB-Signal%20Processing-blue)
![Research](https://img.shields.io/badge/Domain-Stroke%20Rehab-green)
![License](https://img.shields.io/badge/License-Research%20Use-lightgrey)

A MATLAB pipeline for processing lower-limb EMG signals and extracting muscle synergies in gait rehabilitation. Takes raw recordings from 7 leg muscles (listed below), filters them, and uses **Non-Negative Matrix Factorization (NNMF)** to identify the quantities and attributes of coordinated muscle patterns a patient uses.

> **Clinical Principle Guiding Our Hypothesis:** Generally, fewer synergies = more simplified motor control, often indicating greater stroke severity. A literature value of 90.5% was the threshold for an activated synergy, meaning anything above the parameter was excluded due to diminished explanatory value.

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

### Variance Accounted For (VAF) threshold

Tests **1 → 7 synergies**. Records the first *m* where:

```
VAF = 100 × ( 1 - ‖V - W×H‖² / ‖V‖² )  >  90%
```

---

## Lower Muscles Groups of Interest

| Code | Muscle | Location |
|------|--------|----------|
| `VM` | Vastus Medialis | Inner quadricep |
| `RF` | Rectus Femoris | Mid quad |
| `BF` | Biceps Femoris | Hamstring |
| `ST` | Semitendinosus | Hamstring |
| `TA` | Tibialis Anterior | Shin |
| `SO` | Soleus | Deep Calf |
| `LG` | Lateral Gastrocnemius | Outer Calf |

---

## Requirements

- MATLAB with Signal Processing Toolbox
- Custom `Lowpass()` function
- EMG Data for above muscle groups: specific structuring of data is TBD

---

## Output from EMG (code found within 'NNMF with EMG Graphs')

<img width="890" height="572" alt="Screenshot 2026-04-21 at 3 00 39 PM" src="https://github.com/user-attachments/assets/57359fc3-0d3f-4ef2-90d0-22e609b7e916" />


---

## Output Map
<img width="647" height="548" alt="Figure 1" src="https://github.com/user-attachments/assets/163a69c0-9dd4-4bc5-ab19-2c7002794cb6" />

<img width="613" height="481" alt="Figure 2" src="https://github.com/user-attachments/assets/12fe55ca-b7e7-4f5d-b60a-7e407ae9cd9a" />

Possible synergy explanations:

1. Quadriceps muscle w/ the soleus muscles = weight-bearing during stance phase.

2. Co-activated TA with plantar flexors = compensation mechanism.

3. Hamstring heavy synergy -- knee flexion in later stance.


<img width="574" height="502" alt="Figure 3" src="https://github.com/user-attachments/assets/b6d7f821-79fc-4099-b27d-502edb87df19" />

<img width="847" height="714" alt="Figure 4" src="https://github.com/user-attachments/assets/79572ca0-46f7-4a3a-a718-5709a7d84c1c" />


## Reference Figures

1. <img width="850" height="270" alt="image" src="https://github.com/user-attachments/assets/50b1c214-47f4-4e26-a652-274dfc58b6d7" />

[1] Sherratt, Freddie & Plummer, Andrew & Iravani, Pejman. (2021). Understanding LSTM Network Behaviour of IMU-Based Locomotion Mode Recognition for Applications in Prostheses and Wearables. Sensors. 21. 1264. 10.3390/s21041264. 



