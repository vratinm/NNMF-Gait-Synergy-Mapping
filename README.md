<img width="854" height="722" alt="Screenshot 2026-04-28 at 4 27 35 PM" src="https://github.com/user-attachments/assets/48ea8c8a-4e42-4d2f-8a08-7225fbb81e20" />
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

# Muscle Reference

| Code | Muscle | Location | Purpose during walking |
|------|--------|----------|----------------------|
| `VM` | Vastus Medialis | Inner quadricep | Extends the knee and stabilises the patella during weight acceptance and mid-stance |
| `RF` | Rectus Femoris | Mid quad | Extends the knee at loading response; also flexes the hip to advance the limb during swing |
| `BF` | Biceps Femoris | Hamstring | Decelerates the swinging leg before heel strike; assists hip extension in early stance |
| `ST` | Semitendinosus | Hamstring | Works with BF to control knee flexion at pre-swing and decelerate the leg before contact |
| `TA` | Tibialis Anterior | Shin | Dorsiflexes the foot at heel strike to prevent foot slap; lifts the foot during swing for clearance |
| `SO` | Soleus | Deep Calf | Plantarflexes the foot at push-off to generate forward propulsion at terminal stance |
| `LG` | Lateral Gastrocnemius | Outer Calf | Works with SO to produce push-off propulsion; also assists knee flexion at the start of swing |

---

## Requirements

- MATLAB with Signal Processing Toolbox
- Custom `Lowpass()` function
- EMG Data for above muscle groups: specific structuring of data is TBD

---

## Output from EMG (code found within 'NNMF with EMG Graphs')

<img width="859" height="616" alt="Screenshot 2026-04-28 at 4 24 01 PM" src="https://github.com/user-attachments/assets/d3daa801-626e-4ba6-8bf6-922a29372a9c" />


---

## Output Map
<img width="610" height="577" alt="Figure 1 Upd" src="https://github.com/user-attachments/assets/aa24326c-e15f-4bf1-9100-987b5d50e615" />


<img width="633" height="623" alt="Figure 2 Upd" src="https://github.com/user-attachments/assets/73cbe74c-d31a-4188-9e91-4ed952982a08" />

Possible synergy explanations (Old):

1. Quadriceps muscle w/ the soleus muscles = weight-bearing during stance phase.

2. Co-activated TA with plantar flexors = compensation mechanism.

3. Hamstring heavy synergy -- knee flexion in later stance.


<img width="489" height="424" alt="Figure 3 Upd" src="https://github.com/user-attachments/assets/4f1ce29c-77f9-41e1-aa18-cbad5065363c" />


<img width="864" height="720" alt="Screenshot 2026-04-28 at 4 28 09 PM" src="https://github.com/user-attachments/assets/c39df7af-ff74-4e65-ad18-be9cc9ccc8b8" />


## Reference Figures

1. <img width="850" height="270" alt="image" src="https://github.com/user-attachments/assets/50b1c214-47f4-4e26-a652-274dfc58b6d7" />

[1] Sherratt, Freddie & Plummer, Andrew & Iravani, Pejman. (2021). Understanding LSTM Network Behaviour of IMU-Based Locomotion Mode Recognition for Applications in Prostheses and Wearables. Sensors. 21. 1264. 10.3390/s21041264. 



