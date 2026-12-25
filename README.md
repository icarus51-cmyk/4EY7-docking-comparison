# 4EY7-docking-comparison
3D molecular docking of Donepezil, Rivastigmine, and Metformin on human acetylcholinesterase (4EY7) compared with 2D BBB descriptors (Project 1).
# 4EY7-docking-comparison (v1.0)

A beginner structure-based drug discovery project comparing 3D molecular docking scores on **human acetylcholinesterase (PDB ID: `4EY7`)** alongside 2D passive blood–brain barrier (BBB) physicochemical descriptors.

## Results Summary
All three ligands were docked into `4EY7` using **CB-Dock2 (AutoDock Vina)** and confirmed to occupy the active-site gorge (contacting key residues including `SER203`, `HIS447`, `TRP286`, and `TRP86`).

| Compound | Group | MW | LogP | TPSA (Å²) | Passes Basic BBB Rule | Vina Score (kcal/mol) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Donepezil** | CNS / Alzheimer's | 379.5 | 4.36 | 38.8 | True | -12.2 |
| **Rivastigmine** | CNS / Alzheimer's | 250.3 | 2.76 | 32.8 | True | -8.2 |
| **Metformin** | Peripheral Control | 129.2 | -1.03 | 89.0 | False | -5.7 |

## Key Takeaway & Limitations
* The predicted binding energies ($\Delta G$) follow the expected biological ranking: **Donepezil (`-12.2`) > Rivastigmine (`-8.2`) > Metformin (`-5.7`)**, matching the 2D BBB filter separation.
* **Caveat:** AutoDock Vina scores are fast computational estimates for ranking poses—not wet-lab $K_i$ or $\text{IC}_{50}$ measurements. Non-covalent docking also omits water dynamics, protein flexibility, and Rivastigmine's pseudo-irreversible covalent interaction with `SER203`.

## Tools Used
* **CB-Dock2** (cavity detection & AutoDock Vina docking)
* **Python (Google Colab):** RDKit, Pandas, Matplotlib
