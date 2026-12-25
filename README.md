# Kamran Heydarov

**M.Sc. in Chemoinformatics** · University of Strasbourg (Strasbourg, France)  
*B.Sc. in Chemical Engineering (ASOIU / UFAZ)*

[Website](https://kammmran.github.io) · [CV (PDF)](https://kammmran.github.io/docs/cv.pdf) · [PyPI](https://pypi.org/user/kammmran/) · [LinkedIn](https://www.linkedin.com/in/kamranheydarov/) · [Email](mailto:k.a.heydarov@gmail.com)

---

### Research Focus

I work at the seam of molecular thermodynamics, representation design, and machine learning: auditing chemical-space bias and homologous leakage in experimental repositories, validating composition-aware QSPR and message-passing GNN models against wet-lab syntheses and classical baselines, and maintaining tested open-source Python packages for chemists.

- **Preprint:** **K. Heydarov**, *Lorentzian reaction cartography reconciles chemical ontologies and audits annotations*, **ChemRxiv** (Nov 2026) — [`10.26434/chemrxiv.15012959/v1`](https://doi.org/10.26434/chemrxiv.15012959/v1)
- **Conference Poster:** S. Baybekov, D. Aghamaliyeva, **K. Heydarov**, O. Abdullayev, Kh. Gaybaliyeva, A. Talybov, R. Azizov, V. Abbasov, *QSPR Models for Predicting Density and Refractive Index of Ionic Liquid Binary Mixtures*, **Strasbourg Summer School in Chemoinformatics (CS3-2026)** ([abstract](https://infochim.u-strasbg.fr/IMG/pdf/p34_kamran_heydarov_abstract_poster_cs3-2026.pdf))

---

### Selected Open-Source Software & Research

- **[Atlas (`HyperRxn-Atlas`)](https://kammmran.github.io/atlas)** — Linear-time streaming Lorentz-model hierarchical clustering engine (Python/Rust) and interactive 2D/3D Poincaré reaction-space atlas scaling to 10⁵–10⁶ reactions to audit SMARTS ontology conflicts and condition cliffs.
- **[`ILQSPR` & M1 Chemical Space](https://github.com/sbaybekov/qspr-il-density-refractive-index)** ([app](https://qspr-il-density-refractive-index.streamlit.app/) · [docs](https://ilqspr.readthedocs.io/en/latest/) · [UMAP explorer](https://kammmran.github.io/umap)) — Curated 300,000+ NIST ILThermo measurements showing >92% alkyl-chain near-twins in public bulk datasets; built IL-grouped XGBoost mixture ensembles (R² = 0.90–0.96) externally validated on 31 newly synthesized ammonium–carboxylate ionic liquids.
- **[`pyionics`](https://pypi.org/project/pyionics/)** — Open-source Python library on PyPI automating NIST ILThermo dataset retrieval, JSON flattening, canonical SMILES resolution, and phase-equilibrium / heat-capacity workflows.
- **[`molic`](https://pypi.org/project/molic/)** ([docs](https://kammmran.github.io/molic/)) — Schema-validated JSON/YAML chemistry format (v0.1.4, Apache-2.0, 103+ tests) succeeding CML with atom-graph consistency checks across molecules, proteins, and spectra (SMILES, SDF, PDB, CML, XYZ).
- **[`ENodorIM`](https://github.com/kammmran/ENodorIM)** ([live app](https://kammmran.github.io/ENodorIM/#/)) — Data-driven human olfaction simulator reconciling cell-assay responses across 432 human odorant GPCRs (M2OR/UniProt/GPCRdb), where learned classifiers outperform chiral Morgan similarity on 22/31 well-sampled receptors alongside competitive Hill/EC50 mixture kinetics.
- **[Forward & Inverse ¹³C/¹H NMR Elucidation](https://kammmran.github.io/projects.html#nmr-elucidation)** — Paired-split benchmark across 3,323 held-out *nmrshiftdb2* molecules where a PyTorch message-passing GNN cuts ¹³C MAE from 3.12 ppm (HOSE lookup) to `1.34 ppm` (R² = 0.998), inverted via Hungarian peak assignment for isomer ranking.
- **[`marimo4obs`](https://github.com/kammmran/marimo4obs)** — TypeScript Obsidian plugin executing reactive `marimo` Python notebooks inside vaults.
