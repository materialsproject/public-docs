---
description: >-
  How the phonon dispersions, densities of states, and thermodynamic
  properties on the Materials Project (MP) website are calculated.
---

# Phonon Dispersion

## Introduction

A phonon is a collective excitation of a set of atoms in condensed matter. These excitations can be decomposed into different modes, each being associated with an energy that corresponds to the frequency of the vibration. The different energies associated with each vibrational mode constitute the phonon vibrational spectra (or phonon band structure). The vibrational spectra of materials play an important role in physical phenomena such as thermal conductivity, superconductivity, ferroelectricity and carrier thermalization.

There are different methods to calculate the vibrational spectra from first principles with density functional theory (DFT). They can be obtained from the Fourier transform of atomic trajectories in a molecular dynamics run, from finite differences of the forces with respect to atomic displacements, or directly from density functional perturbation theory (DFPT). The Materials Project (MP) hosts two phonon datasets, computed with two of these methods.

|                                  | DFPT dataset                       | Materials Project's Harmonic Phonon Database                          |
| -------------------------------- | ---------------------------------- | --------------------------------------------------------------------- |
| Method                           | DFPT                               | Displaced supercells, with force constants fitted by Pheasy           |
| DFT code                         | ABINIT                             | Vienna ab initio Simulation Package (VASP)                            |
| Exchange-correlation functional  | PBEsol                             | PBEsol (PBEsol+U for transition-metal oxides and fluorides)           |
| Number of materials              | 1,512                              | 29,615                                                                |
| Band structure paths             | Setyawan-Curtarolo                 | Setyawan-Curtarolo, Hinuma, and Latimer-Munro                         |
| Force constants available        | No                                 | Yes                                                                   |
| `phonon_method` in `mp-api`      | `"dfpt"`                           | `"pheasy"`                                                            |
| Reference                        | [\[1\]](phonon-dispersion.md#references) | [\[2\]](phonon-dispersion.md#references)                        |

On this page, "the Pheasy data" means the Materials Project's Harmonic Phonon Database.

## Harmonic phonons

Both datasets use the harmonic approximation. The interatomic force constants (IFCs) $$\Phi_{\alpha\beta}^{lk,l'k'}$$ are the second derivatives of the total energy with respect to the displacements of atom $$k$$ in unit cell $$l$$ along direction $$\alpha$$ and atom $$k'$$ in unit cell $$l'$$ along direction $$\beta$$. The dynamical matrix at wave vector $$\mathbf{q}$$ is

$$
D_{\alpha\beta}(kk',\mathbf{q}) = \frac{1}{\sqrt{m_k m_{k'}}}\sum_{l'}\Phi_{\alpha\beta}^{0k,l'k'}\exp\left[i\mathbf{q}\cdot\left(\mathbf{r}(l'k')-\mathbf{r}(0k)\right)\right]
$$

where $$m_k$$ is the mass of atom $$k$$ and $$\mathbf{r}(lk)$$ is its position. The eigenvalues of the dynamical matrix are the squared phonon frequencies $$\omega_{\mathbf{q},m}^2$$, where $$m$$ labels the mode. Its eigenvectors describe the atomic motion of each mode.

### Thermodynamic properties

The vibrational density of states $$g(\omega)$$ is obtained from an integration over the full Brillouin zone

$$
g(\omega) = \frac{1}{3nN}\sum_{\mathbf{q},m}\delta(\omega-\omega_{\mathbf{q},m})
$$

where $$n$$ is the number of atoms per unit cell and $$N$$ is the number of unit cells. The expressions for the Helmholtz free energy $$\Delta F$$, the phonon contribution to the internal energy $$\Delta E_{\text{ph}}$$, the constant-volume specific heat $$C_v$$ and the entropy $$S$$ can be obtained in the harmonic approximation [\[3\]](phonon-dispersion.md#references)

$$
\Delta F = 3nNk_BT\int_{0}^{\omega_L}\text{ln}\left(2\text{sinh}\frac{\hbar\omega}{2k_BT}\right)g(\omega)d\omega
$$

$$
\Delta E_{\text{ph}} = 3nN\frac{\hbar}{2}\int_{0}^{\omega_L}\omega\text{coth}\left(\frac{\hbar\omega}{2k_BT}\right)g(\omega)d\omega
$$

$$
C_v = 3nNk_B\int_{0}^{\omega_L}\left(\frac{\hbar\omega}{2k_BT}\right)^2\text{csch}^2\left(\frac{\hbar\omega}{2k_BT}\right)g(\omega)d\omega
$$

$$
S = 3nNk_B\int_{0}^{\omega_L}\left(\frac{\hbar\omega}{2k_BT}\text{coth}\left(\frac{\hbar\omega}{2k_BT}\right) - \text{ln}\left(2\text{sinh}\frac{\hbar\omega}{2k_BT}\right)\right)g(\omega)d\omega
$$

where $$k_B$$ is the Boltzmann constant and $$\omega_L$$ is the largest phonon frequency.

## DFPT dataset

The DFPT dataset was computed by Petretto et al. [\[1\]](phonon-dispersion.md#references).

### Formalism

In the density functional perturbation theory formalism the derivatives of the total energy with respect to a perturbation are directly obtained from the self-consistency loop [\[4\]](phonon-dispersion.md#references). For a generic point **q** in the Brillouin zone the phonon frequencies $$\omega_{\mathbf{q},m}$$ and eigenvectors $$U_m(\mathbf{q}\kappa'\beta)$$ are obtained by solving of the generalized eigenvalue problem

$$
\sum_{\kappa'\beta}\widetilde{C}_{\kappa\alpha,\kappa'\beta}(\mathbf{q})U_m(\mathbf{q}\kappa'\beta) = M_{\kappa}\omega^2_{\mathbf{q},m}U_m(\mathbf{q}\kappa\alpha)
$$

where $$\kappa$$ labels the atoms in the cell, $$\alpha$$ and $$\beta$$ are cartesian coordinates and $$\widetilde{C}_{\kappa\alpha,\kappa'\beta}(\mathbf{q})$$ are the interatomic force constants in reciprocal space, which are related to the second derivatives of the energy with respect to atomic displacements. These values have been obtained by performing a Fourier interpolation of those calculated on a regular grid of **q**-points obtained with DFPT.

### Calculation details

All the DFT and DFPT calculations are performed with the ABINIT software package [\[5,6\]](phonon-dispersion.md#references).

The PBEsol [\[7\]](phonon-dispersion.md#references) semilocal generalized gradient approximation exchange-correlation functional (XC) is used for the calculations. This functional is proven to provide accurate phonon frequencies compared to experimental data [\[8\]](phonon-dispersion.md#references). The pseudopotentials are norm-conserving [\[9\]](phonon-dispersion.md#references) and taken from the pseudopotentials table Pseudo-dojo version 0.3 [\[10\]](phonon-dispersion.md#references).

The plane wave cutoff is chosen based on the hardest element for each compound, according to the values suggested in the Pseudo-dojo table. The Brillouin zone is sampled using equivalent **k**-point and **q**-point grids that respect the symmetries of the crystal with a density of approximately 1500 points per reciprocal atom and the **q**-point grid is always $$\Gamma$$-centered [\[11\]](phonon-dispersion.md#references).

All the structures are relaxed with strict convergence criteria, i.e. until all the forces on the atoms are below $$10^{-6}$$ Ha/Bohr and the stresses are below $$10^{-4}$$ Ha/Bohr$$^3$$.

The primitive cells and the band structures are defined according to the conventions of Setyawan and Curtarolo [\[12\]](phonon-dispersion.md#references).

## Materials Project's Harmonic Phonon Database

The Materials Project's Harmonic Phonon Database contains harmonic phonons for 29,615 materials [\[2,13\]](phonon-dispersion.md#references). The starting structures are non-magnetic MP materials with up to 60 atoms in the primitive cell, from all seven crystal systems. The calculations were run with the phonon workflow in atomate2 [\[14\]](phonon-dispersion.md#references), which fits the IFCs with Pheasy [\[15\]](phonon-dispersion.md#references). The band structures are stored along the Setyawan-Curtarolo [\[12\]](phonon-dispersion.md#references), Hinuma [\[16\]](phonon-dispersion.md#references), and Latimer-Munro [\[17\]](phonon-dispersion.md#references) paths, which are all available in pymatgen [\[18\]](phonon-dispersion.md#references).

### Calculation details

All DFT calculations are performed with VASP 6.4.2 [\[19\]](phonon-dispersion.md#references), using the projector augmented-wave method [\[20\]](phonon-dispersion.md#references) and the MP-recommended pseudopotentials [\[21\]](phonon-dispersion.md#references). The exchange-correlation functional is PBEsol [\[7\]](phonon-dispersion.md#references). For transition-metal oxides and fluorides, Hubbard U corrections are applied with the [MP U values](materials-methodology/calculation-details/gga+u-calculations/hubbard-u-values.md).

The primitive cell from MP is relaxed in two steps. The plane-wave cutoff is 600 eV and the **k**-point mesh is set with a `KSPACING` of 0.15 Å$$^{-1}$$. The relaxation stops when the forces are below $$10^{-4}$$ eV/Å, with an electronic convergence of $$10^{-7}$$ eV.

Supercells are built so that each lattice parameter exceeds 12 Å. Static calculations on the displaced supercells use the same convergence criteria. The forces on the undisplaced supercell are subtracted from the forces on each displaced supercell.

For semiconductors and insulators, the high-frequency dielectric tensor and the Born effective charges are computed with DFPT in VASP. They are used for the non-analytical correction, which gives the splitting of the longitudinal and transverse optical modes near $$\Gamma$$. The correction follows Gonze and Lee [\[4\]](phonon-dispersion.md#references), as implemented in Phonopy [\[22\]](phonon-dispersion.md#references).

### Force constant fitting

If the Phonopy finite-displacement method needs at most 3 displaced supercells, single atoms are displaced by 0.01 Å and the IFCs are fitted by ordinary least squares. Otherwise, $$N_{\text{RD}}$$ supercells are generated in which every atom is displaced by 0.01 Å along a random direction, with

$$
N_{\text{RD}} = \left\lceil 1.8\left\lceil\frac{n_{\text{fp}}}{3n_{\text{atom}}}\right\rceil\right\rceil + 1
$$

where $$n_{\text{fp}}$$ is the number of free IFC parameters and $$n_{\text{atom}}$$ is the number of atoms in the supercell. The forces from all displaced supercells form a linear system $$F_{\text{DFT}} = A\varphi$$, where $$\varphi$$ holds the independent IFCs and $$A$$ is built from the displacements. Pheasy solves it with compressive sensing [\[23\]](phonon-dispersion.md#references) and the least absolute shrinkage and selection operator (LASSO) [\[24\]](phonon-dispersion.md#references)

$$
\varphi = \arg\min_{\varphi}\left\{\sum_{p}\left[F_{\text{DFT},p}-(A\varphi)_p\right]^2 + \lambda\sum_{m}|\varphi_m|\right\}
$$

where $$p$$ runs over all force components and $$m$$ over the independent IFCs. The weight $$\lambda$$ is chosen by five-fold cross-validation.

Every fit enforces the crystal symmetry and the acoustic sum rule (ASR). The fit can also enforce the Born-Huang rotational invariance conditions and the Huang equilibrium conditions [\[25\]](phonon-dispersion.md#references). When the non-analytical correction is applied, these conditions can include its dipole-dipole term. Six constraint sets are tried in order, from the strictest to the ASR alone. Without the non-analytical correction, only the three sets without the dipole-dipole term are tried. The relative fitting error of a fit is

$$
\sigma = \sqrt{\frac{\left\|F_{\text{DFT}}-A\varphi\right\|_2^2}{\left\|F_{\text{DFT}}\right\|_2^2}}
$$

For each material, the first set that meets two conditions is kept. Its $$\sigma$$ is at most 1.5 times that of the ASR-only fit. Its root-mean-square force error is below 0.01 eV/Å. The kept set is stored as `pheasy_fit_route` in the `summary.json.gz` file of each material in the Zenodo dataset [\[13\]](phonon-dispersion.md#references).

If the phonons have imaginary modes below $$-0.1$$ THz and the supercell has fewer than 150 atoms, the supercell is enlarged by one unit cell along each lattice vector and the calculation is repeated once. This was done for 1,778 materials.

### Phonon stability classification

Each phonon dispersion along the Latimer-Munro path is assigned to one of four classes. A frequency counts as imaginary only below $$-0.1$$ THz.

| Class                                   | Definition                                                                 | Materials       |
| --------------------------------------- | -------------------------------------------------------------------------- | --------------- |
| Completely real                         | All frequencies are above $$-0.1$$ THz.                                    | 14,582 (49.2%)  |
| Imaginary optical modes                 | The deepest imaginary mode does not lie on the three acoustic branches.    | 6,999 (23.6%)   |
| $$\Gamma$$-artifact                     | An acoustic branch stays below zero all the way from $$\Gamma$$ to the imaginary mode. | 3,237 (10.9%)   |
| Imaginary acoustic modes away from $$\Gamma$$ | An acoustic branch is imaginary, but it is not a $$\Gamma$$-artifact. | 4,797 (16.2%)   |

When a dispersion has more than one kind of imaginary mode, the class of the deepest imaginary mode is used. The acoustic branches are followed from $$\Gamma$$ by matching eigenvectors at neighboring **q**-points. Imaginary optical modes and imaginary acoustic modes away from $$\Gamma$$ can be physical. Such a mode means the structure is not at an energy minimum. Modes that lie between the **q**-points sampled by the supercell can also be interpolation artifacts. The DFPT dataset has fewer $$\Gamma$$-artifacts, because its dense **q**-point meshes resolve the phonons near $$\Gamma$$ better [\[2\]](phonon-dispersion.md#references). The class of each material is stored as `phonon_stability_class` in its `summary.json.gz` file in the Zenodo dataset [\[13\]](phonon-dispersion.md#references).

## Accessing the data

Both datasets can be queried with `mp-api`. When a material has data from both datasets, `get_phonon_bandstructure_by_material_id` and `get_phonon_dos_by_material_id` return the Pheasy data unless `phonon_method="dfpt"` is given. `search` without `phonon_method` returns the documents of both datasets.

```python
from mp_api.client import MPRester

with MPRester() as mpr:
    # Phonon band structure and density of states of NaCl from the Pheasy data
    bs = mpr.get_phonon_bandstructure_by_material_id(
        "mp-22862", phonon_method="pheasy", path_type="latimer_munro"
    )
    dos = mpr.get_phonon_dos_by_material_id("mp-22862", phonon_method="pheasy")

    # Second-order force constants
    fcs = mpr.materials.phonon.get_forceconstants_from_material_id(
        "mp-22862", phonon_method="pheasy"
    )

    # Phonon documents of several materials in one query
    docs = mpr.materials.phonon.search(
        material_ids=["mp-22862", "mp-10759", "mp-700"], phonon_method="pheasy"
    )
```

More examples are on the [API examples page](../downloading-data/using-the-api/examples.md#phonons).

The full Pheasy data can also be downloaded from Zenodo [\[13\]](phonon-dispersion.md#references). For each material, it contains the VASP inputs, the relaxed structure, and the energies, forces, and stresses of the supercells. It also contains the force constants, the band structures along the three paths, the density of states, and the thermodynamic properties. For most semiconductors and insulators, it contains the Born effective charges and the dielectric tensor.

## Citation

For the DFPT dataset:

Guido Petretto, Shyam Dwaraknath, Henrique P. C. Miranda, Donald Winston, Matteo Giantomassi, Michiel J. van Setten, Xavier Gonze, Kristin A. Persson, Geoffroy Hautier, Gian-Marco Rignanese, _High-throughput density functional perturbation theory phonons for inorganic materials_, **Scientific Data**, 5, 180065 (2018). [doi:10.1038/sdata.2018.65](https://doi.org/10.1038/sdata.2018.65)

For the Materials Project's Harmonic Phonon Database:

Hrushikesh Sahasrabuddhe, Jiongzhi Zheng, Changpeng Lin, Aaron Kaplan, Tyler Mathis, Patrick Huck, Guido Petretto, Louis Alaerts, Janine George, Nicola Marzari, Kristin A. Persson, Geoffroy Hautier, Anubhav Jain, _A High-Throughput ab initio Database of Harmonic Phonon Properties for Inorganic Crystals_, **ChemRxiv** (2026). [doi:10.26434/chemrxiv.15004632/v1](https://doi.org/10.26434/chemrxiv.15004632/v1)

## References

\[1]: Petretto, G. et al. High-throughput density-functional perturbation theory phonons for inorganic materials. Scientific Data 5, 180065 (2018)

\[2]: Sahasrabuddhe, H. et al. A High-Throughput ab initio Database of Harmonic Phonon Properties for Inorganic Crystals. ChemRxiv (2026). [doi:10.26434/chemrxiv.15004632/v1](https://doi.org/10.26434/chemrxiv.15004632/v1)

\[3]: C. Lee & X. Gonze, Ab initio calculation of the thermodynamic properties and atomic temperature factors of SiO2 α-quartz and stishovite. Phys. Rev. B 51, 8610 (1995)

\[4]: Gonze, X. & Lee, C. Dynamical matrices, Born effective charges, dielectric permittivity tensors, and interatomic force constants from density functional perturbation theory. Phys. Rev. B 55, 10355–10368 (1997)

\[5]: Gonze, X. et al. First-principles computation of material properties: the Abinit software project. Computational Materials Science 25, 478 – 492 (2002)

\[6]: Gonze, X. et al. ABINIT: First-principles approach to material and nanosystem properties. Computer Physics Communications 180, 2582 – 2615 (2009)

\[7]: Perdew, J. P. et al. Restoring the density-gradient expansion for exchange in solids and surfaces. Phys. Rev. Lett. 100, 136406 (2008)

\[8]: He, L. et al. Accuracy of generalized gradient approximation functionals for density-functional perturbation theory calculations. Phys. Rev. B 89, 064305 (2014)

\[9]: Hamann, D. R. Optimized norm-conserving Vanderbilt pseudopotentials. Phys. Rev. B 88, 085117 (2013)

\[10]: van Setten, M., Giantomassi, M., Bousquet, E., Verstraete, M.J., Hamann, D.R., Gonze, X. & Rignanese, G.-M., et al. The PseudoDojo: Training and grading a 85 element optimized norm-conserving pseudopotential table (2018). Computer Physics Communications 226, 39.

\[11]: Petretto, G., Gonze, X., Hautier, G. & Rignanese, G.-M. Convergence and pitfalls of density functional perturbation theory phonons calculations from a high-throughput perspective. Computational Materials Science 144, 331 – 337 (2018)

\[12]: Setyawan, W. & Curtarolo, S. High-throughput electronic band structure calculations: Challenges and tools. Computational Materials Science 49, 299 – 312 (2010)

\[13]: Sahasrabuddhe, H. et al. Materials Project Harmonic Phonon Dataset v1.2 (29,615 compounds). Zenodo (2026). [doi:10.5281/zenodo.24510482](https://doi.org/10.5281/zenodo.24510482)

\[14]: Ganose, A. M. et al. Atomate2: Modular workflows for materials science. Digital Discovery (2025). [doi:10.1039/d5dd00019j](https://doi.org/10.1039/d5dd00019j)

\[15]: Lin, C., Han, J., Xu, B. & Marzari, N. First-principles phonon physics using the Pheasy code. npj Computational Materials (2026). [doi:10.1038/s41524-026-02163-1](https://doi.org/10.1038/s41524-026-02163-1)

\[16]: Hinuma, Y., Pizzi, G., Kumagai, Y., Oba, F. & Tanaka, I. Band structure diagram paths based on crystallography. Computational Materials Science 128, 140-184 (2017)

\[17]: Munro, J. M., Latimer, K., Horton, M. K., Dwaraknath, S. & Persson, K. A. An improved symmetry-based approach to reciprocal space path selection in band structure calculations. npj Computational Materials 6, 112 (2020)

\[18]: Ong, S. P. et al. Python Materials Genomics (pymatgen): A robust, open-source python library for materials analysis. Computational Materials Science 68, 314-319 (2013)

\[19]: Kresse, G. & Furthmüller, J. Efficient iterative schemes for ab initio total-energy calculations using a plane-wave basis set. Phys. Rev. B 54, 11169 (1996)

\[20]: Blöchl, P. E. Projector augmented-wave method. Phys. Rev. B 50, 17953 (1994)

\[21]: Horton, M. K. et al. Accelerated data-driven materials science with the Materials Project. Nature Materials 24, 1522-1532 (2025). [doi:10.1038/s41563-025-02272-0](https://doi.org/10.1038/s41563-025-02272-0)

\[22]: Togo, A. First-principles phonon calculations with phonopy and phono3py. Journal of the Physical Society of Japan 92, 012001 (2023)

\[23]: Zhou, F., Nielson, W., Xia, Y. & Ozoliņš, V. Compressive sensing lattice dynamics. I. General formalism. Phys. Rev. B 100, 184308 (2019)

\[24]: Tibshirani, R. Regression shrinkage and selection via the lasso. Journal of the Royal Statistical Society Series B 58, 267-288 (1996)

\[25]: Lin, C., Poncé, S. & Marzari, N. General invariance and equilibrium conditions for lattice dynamics in 1D, 2D, and 3D materials. npj Computational Materials 8, 236 (2022)
