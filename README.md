# EMG Muscle Synergy Analysis (NNMF)
A MATLAB pipeline for processing EMG signals and extracting muscle synergies in stroke rehabilitation research.

What It Does
Takes raw leg muscle electrical recordings from stroke patients during walking, cleans them up, and uses Non-Negative Matrix Factorization (NNMF) to find how many coordinated muscle patterns (synergies) a patient uses. Fewer synergies = more simplified motor control, often indicating greater stroke severity.

Raw EMG → Filter & Clean → Ensemble Average → Label P/NP → NNMF → Synergy Count

StageWhat HappensFilterBandpass (20–500 Hz) → Demean → Rectify → Envelope (10 Hz LP) → NormalizeScreenKeeps only participants with valid, NaN-free EMG dataEnsembleResamples each stride to 101 points, averages across all stridesLabelRenames muscles as Paretic (P) or Non-Paretic (NP) based on affected sideNNMFDecomposes 7-muscle matrix; finds minimum synergies for ≥90% VAF

Key Concepts
NNMF decomposes the EMG matrix V into:

W — synergy timing patterns (when each synergy fires)
H — muscle weightings (which muscles belong to each synergy)

V ≈ W × H
VAF (Variance Accounted For) measures reconstruction quality. The script tests 1–7 synergies and picks the lowest number that exceeds 90% VAF.


# syneRgies Model

Utilizing code from the syneRgies Model (found here: https://github.com/alesantuz/musclesyneRgies) to create muscle synergy graphs from EMG data.

<img width="1800" height="1200" alt="Classic_style_meanEMG_dark" src="https://github.com/user-attachments/assets/dcaf4392-aa23-480e-be1c-71b71bb20886" />
<img width="1800" height="1200" alt="classic_style_plot_syn_trials_dark" src="https://github.com/user-attachments/assets/b6425154-ea3c-4156-b712-c363bddaeedf" />
<img width="1600" height="1200" alt="classic_style_classified_syns_UMAP" src="https://github.com/user-attachments/assets/d0e84e4d-f88a-47c9-b4e1-41af3043cd82" />



# Muscle-Spasticity-Model-Application-onto-Post-Stroke-Gait
Applying the muscle spasticity model outlined in the "Simulating Muscle Spasticity in Children with Cerebral Palsy" OpenSim deck to Post-Stroke gait.
Email vratinmankidy2027@u.northwestern.edu for any questions.

**Questions while making:**
1. Does the length of indentation matter?
2. README manuals without images -- are they still beneficial? How to include images in all types of README manuals.
3. I see the value in periodical updates, but unsure how to rank them in terms of importance. Easy to become overwhelmed.

**First Updated January 20th 2025:**
Extended Manual for mapping the SimTK Spasticity Model onto MATLAB. Found at this link: https://simtk.org/frs/?group_id=1499
A manual is available in the initial download. This guide is  meant to clarify the confusions that arose for me during the process that you may also encounter.
 
**Prerequisites & Downloads**
1. Windows OS
2. MATLAB

**Downloads**
1. OpenSim
2. OpenSim API configured to MATLAB (instructions can be found https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53089380/Scripting+with+Matlab)
3. GPOPS-II, must be 'purchased' with a Northwestern email to be able to get it for free. This also requires a valid MATLAB license. It takes 1-2 days for processing, and then the download code should be sent
4. ADiGator.

**Downloads**
Running the extensions. Both the GPOPS-II and AdiGator downloads have simple processes that involve running their designated licensing software once in MATLAB.

**First step of the manual:**
1. Create a folder named 'simcpspasticity'
2. Create subfolders 'Data' and 'OpenSim'
3. Upon downloading all the subject files 's1' all the way to 's12', drag the s1 folder under s1/simcpspasticity-data-s1/Data and paste into simcpspasticity/Data
4. Repeat for the OpenSim section

**For running each module.**
My computer required me to manually set each path. This means upon setting your working location, you must open each file that is prompted to be missing in the terminal, and allow MATLAB to set the path.
I will update this part if a solution is found. These parts can be found in the various folders

**ERROR AS OF 1/20/25**
SpasticityGait unfortunately stopped at line 612 due to the lack of 'suptitle' command
