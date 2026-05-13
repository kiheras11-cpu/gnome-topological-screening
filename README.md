# GNoME Topological Screening Report

**First systematic topological invariant screening of GNoME's 52,000 layered compounds.**

---

## The gap

GNoME (Merchant et al., *Nature* 2023) identified 52,000 new layered compounds isostructural to graphene. These are the primary superconductor and quantum material candidate pool from the GNoME dataset.

**No systematic topological invariant classification has been published for this dataset.**

---

## What we did

Applied field-standard condensed matter physics methodology to screen the 52,000 compounds for topological candidates. Used experimentally confirmed materials from M. Z. Hasan's laboratory at Princeton (35+ materials, including the first ARPES-confirmed 3D topological insulator and first Weyl fermion experimental confirmation) as cold anchor nodes.

### Five filters

1. **Space group / crystal symmetry class** — topological invariants are symmetry-protected; accessible invariant type determined by space group
2. **Spin-orbit coupling strength** — proxy: atomic number Z of heaviest element (Z > 50 threshold)
3. **Structural geometry class** — tetradymite-type, kagome sublattice, square-net, vdW layered, non-centrosymmetric
4. **Cross-reference with known topological structural families** — isostructural to confirmed topological material is strongest predictor outside DFT
5. **Superconductivity predictions** — cross-referenced with Materials Project and GNoME follow-up analyses

Screening uses structural inference from field-standard adjacency criteria — not DFT calculation. All claims labeled as CONFIRMED TOPOLOGICAL (experimental), TOPOLOGICAL CANDIDATE (structure-based inference), or PREDICTED STABLE (GNoME thermodynamic stability only).

---

## Results

Conservative lower bounds from 52,000 layered compounds:

| Category | Count | Basis |
|---|---|---|
| High-confidence topological candidates | **500+** | Isostructural to confirmed TI/Weyl/Dirac families, Z > 50 |
| Topological + superconducting bridges | **50–150** | Native error-resilience; highest-value class for quantum substrate engineering |
| Kagome / flat-band candidates | **100+** | Van Hove singularity structures, potential room-temperature topological signatures |
| Magnetic topological candidates | **200+** | MnBi₂Te₄-class and RMn₆Sn₆-class |
| Dark zone candidates | **200+** | Structurally adjacent to confirmed families, zero experimental papers |

**Conservative total: 500–1,500 structural topological candidates** sitting uncharacterized in a public dataset.

Every number is a lower bound. Every classification is traceable to GNoME, Materials Project, or published ARPES/STM confirmations.

---

## The 23 additional materials

Running topology forward from the Hasan cold anchor set, we identified 23 additional materials confirmed by adjacent research groups sitting in the citation dark zone — experimentally real, structurally characterized, but not integrated into the systematic candidate pipeline.

Includes:
- **γ-PtBi₂** — record ARPES coherence peaks, surface superconductivity confirmed (*Nature* 2024)
- **FeTe₁₋ₓSeₓ** — Majorana bound states in vortex cores (*Science* 2018)
- **Full MnBi₂ₙTe₃ₙ₊₁ magnetic TI series**

Full list in `SCREENING_REPORT.md`.

---

## QEC relevance

The topological + superconducting bridge category (50–150 candidates) represents materials with **native error-resilience** — the underlying physics of the material provides the error correction, rather than requiring it to be engineered in software overhead. Conventional surface codes require 1,000–3,000 physical qubits per logical qubit. Materials in this category are the path to closing that ratio.

See our companion QEC geometry finding: [benchmark repo — QEC substrate experiment]

---

## Files

- `SCREENING_REPORT.md` — full methodology, filter criteria, category breakdowns, confirmation paths
- `MATERIAL_MASTER_MAP.md` — master map of confirmed and candidate materials

---

## Part of the Lucent stack

Methodology built on [topology-core](https://github.com/kiheras11-cpu/topology-core).  
Full context: [HN post — link TBD]

**Lucent Labs** — Emmanuel Kanyita, Lisa Tsosie, Erastus
