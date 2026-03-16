## Compounds

| Compound | CIF | QE (GIPAW) | Gaussian (GIAO) | NBO |
|----------|-----|-----------|-----------------|-----|
| Lamivudine | ✓ | ✓ | ✓ | ✓ |
| Lamivudine hydrochloride | ✓ | ✓ | ✓ | ✓ |
| Lamivudine biphthalate | ✓ | ✓ | — | ✓ |
| Lamivudine salicylate | ✓ | ✓ | ✓ | ✓ |
| α-Glycine | ✓ | ✓ | — | — |
| TMS (reference) | ✓ | ✓ | ✓ | — |

---

## Repository Structure

```
CIF/                    Crystal structure files (from CSD)
QE/                     Quantum ESPRESSO input/output files (DFT-GIPAW)
  <compound>/
    *_pw_*.in           SCF (pw.x) input
    *_pw_*.out          SCF output
    *_nmr_*.in          GIPAW (gipaw.x) input
    *_nmr_*.out         GIPAW output
    *.nmr.magres        NMR shielding tensors (MAGRES format)
Gaussian/               Gaussian 09 input/output files (GIAO)
  <compound>/
    *_nmr.log           Gaussian output
NBO/                    Natural Bond Orbital output files
  *_NBO.out             NBO output (Gaussian 09, M062X with H optimization)
```

---

## Computational Details

### DFT-GIPAW (Quantum ESPRESSO 6.3)

- Pseudopotentials: `pbe-tm-new-gipaw-dc` (norm-conserving, all atoms)
- Plane-wave cutoff (`ecutwfc`): 100 Ry (≈ 1360.6 eV)
- SCF convergence threshold (`conv_thr`): 10⁻⁷ Ry
- k-point grid: 2 × 2 × 2 (Monkhorst–Pack)
- File suffix convention: `_<ecutwfc>_<kgrid>_<kshift>` (e.g., `_100_222_111`)

### GIAO (Gaussian 09)

- Geometry optimization: B3LYP/cc-pVTZ
- NMR shielding: B3LYP/cc-pVTZ, GIAO method
- Starting geometry from CSD CIF file

### NBO (Gaussian 09)

- Method: M062X with hydrogen position optimization
- NBO analysis performed on the optimized molecular geometries
- Compounds: Lamivudine, Lamivudine hydrochloride, Lamivudine biphthalate, Lamivudine salicylate

### NMR Reference

TMS (tetramethylsilane) was used as the reference compound for both ¹H and ¹³C chemical shift calculations.

---

## Source Structures

All CIF files were obtained from the Cambridge Structural Database (CSD). The CSD refcode or deposition number is noted inside each `.cif` file header.
