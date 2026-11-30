# Molecular Docking & Cheminformatics Benchmarking of (S)-Ibuprofen in COX-2 (PDB: 4PH9)
[![DOI](https://zenodo.org)](https://doi.org/10.5281/zenodo.24698843)


![Python](https://shields.io)
![AutoDock Vina](https://shields.io)
![RDKit](https://shields.io)
![License](https://shields.io)

## Overview
This project presents a reproducible, cloud-based **Structure-Based Drug Design (SBDD)** and **Cheminformatics** workflow evaluating the binding mode and medicinal chemistry efficiency of **(S)-ibuprofen** within the active site of **Cyclooxygenase-2 (COX-2, PDB ID: `4PH9`)**.

Built entirely in Python using open-source scientific libraries (`AutoDock Vina`, `RDKit`, `Biopython`, `OpenBabel`, and `py3Dmol`), the pipeline bridges **medicinal chemistry** principles with **data science** benchmarking.

---

## Methodology & Workflow

1. **Structural Retrieval & Preparation (`4PH9`):**
   * Isolation of Chain A from the crystallographic COX-2/(S)-ibuprofen complex.
   * Removal of crystallographic waters, detergents (`BOG`, `EDO`), glycans (`NAG`), and non-active-site cofactors.
   * Protonation state adjustment at **physiological pH 7.4** (modeling carboxylic acid NSAIDs in their biologically active carboxylate form, $-\text{COO}^-$).
2. **Redocking Protocol Validation:**
   * Grid box ($20 \times 20 \times 20\text{ \AA}$) centered on the native co-crystallized ligand centroid.
   * Pose validation via **symmetry-corrected heavy-atom RMSD** (`RDKit`), verifying reproduction of the experimental binding geometry ($\text{RMSD} < 2.0\text{ \AA}$).
3. **Comparative Virtual Screening & Data Science:**
   * Batch docking and physicochemical profiling (MW, cLogP, TPSA, HBD/HBA, Lipinski's Rule of Five) across six clinically used NSAIDs: *(S)*-Ibuprofen, *(S)*-Naproxen, Diclofenac, Indomethacin, Meloxicam, and Celecoxib.
   * Evaluation of **Ligand Efficiency ($\text{LE} = -\Delta G / N_{\text{heavy}}$)** to normalize binding affinity by molecular size.

---

## Key Results

![COX-2 NSAID Benchmark](cox2_nsaid_benchmark.png)

* **Selective vs. Non-Selective Affinity:** **Celecoxib** achieved the strongest raw binding affinity ($\approx -10.8\text{ kcal/mol}$), consistent with its larger scaffold accessing the COX-2 hydrophilic side pocket via its sulfonamide group.
* **Superior Ligand Efficiency of (S)-Ibuprofen:** Despite its compact scaffold ($\text{MW} = 206.28\text{ Da}$, 15 heavy atoms), **(S)-ibuprofen** ranked #1 in **Ligand Efficiency ($\text{LE} \approx 0.495\text{ kcal/mol per heavy atom}$)**, far exceeding the standard medicinal chemistry lead threshold ($\text{LE} \ge 0.30$).

---

## Repository Structure
* `Docking_Ibuprofen.ipynb` — Complete reproducible Google Colab / Jupyter notebook.
* `cox2_nsaid_benchmark.csv` — Physicochemical descriptors, binding affinities, and Ligand Efficiency dataset.
* `cox2_nsaid_benchmark.png` — Comparative visualization of COX-2 binding affinity and Ligand Efficiency vs. Molecular Weight.

---

## References
1. Orlando, B. J., Lucido, M. J., & Malkowski, M. G. (2015). *The structure of ibuprofen bound to cyclooxygenase-2*. Journal of Structural Biology, 189(1), 62–66. (PDB ID: `4PH9`)
2. Eberhardt, J., Santos-Martins, D., Tillack, A. F., & Forli, S. (2021). *AutoDock Vina 1.2.0: New Docking Methods, Expanded Force Field, and Python Bindings*. Journal of Chemical Information and Modeling, 61(8), 3891–3898.
3. Hopkins, A. L., Groom, C. R., & Alex, A. (2004). *Ligand efficiency: a useful metric for lead selection*. Drug Discovery Today, 9(10), 430–431.

