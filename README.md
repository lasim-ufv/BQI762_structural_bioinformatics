# BQI762 — Structural Bioinformatics

Hands-on notebooks for **BQI762**, a graduate course in the Programa de Pós-Graduação em
Bioquímica e Biotecnologia of the **Universidade Federal de Viçosa (UFV)**, taught in English
and maintained by **[LaSIM](https://github.com/lasim-ufv)** — Laboratório de Simulações
Moleculares, Departamento de Bioquímica e Biologia Molecular, UFV, Viçosa – MG, Brazil.

Eleven notebooks take you from "I have never written a line of Python" to predicting
structures, docking molecules, running quantum-chemistry calculations, building a force field
by hand, running your own molecular dynamics simulation and analysing the trajectory it
produces — reading the output critically, and knowing what each method can and cannot tell
you.

**You do not need to install anything.** Everything runs in Google Colab, in your browser, on
Google's computers. You need a Google account and a reasonable internet connection.

---

## The notebooks

Click a badge to open that notebook in Colab. **The first thing you do, every time, is make
your own copy** — see [How to work with these notebooks](#how-to-work-with-these-notebooks).

| # | Topic | Open | GPU | What you will be able to do afterwards |
|---|-------|------|-----|----------------------------------------|
| 1 | Environment, Python and MDAnalysis foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook01.ipynb) | optional | Run a notebook, install packages, mount Drive, write basic Python, load a PDB structure into MDAnalysis |
| 2 | Protein analysis with MDAnalysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook02.ipynb) | no | Select atoms, measure distances, angles and dihedrals, compute the radius of gyration, assign secondary structure and build a Ramachandran plot |
| 3 | Nucleic acids: helical vs. non-helical | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook03.ipynb) | no | Compare A-, B- and Z-DNA quantitatively: Watson–Crick distances, rise, twist, backbone torsions — and show numerically why a folded RNA is not a helix |
| 4 | Structure prediction with ColabFold / AlphaFold2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook04.ipynb) | **yes** | Predict a structure from sequence and, more importantly, decide whether to believe it: MSA depth, pLDDT, PAE, recycles — then superpose the prediction on an experimental structure and see whether the confidence was earned |
| 5 | Molecular docking with Gnina | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook05.ipynb) | **yes** | Prepare a receptor and a ligand, find a pocket, dock, read the scores for what they are, and check that a pose is physically possible |
| 6 | Protein–protein docking with HADDOCK3 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook06.ipynb) | no | Turn experimental data into distance restraints, dock two proteins, and grade your own models with the CAPRI criteria and DockQ |
| 7 | Quantum mechanics with Psi4 and RDKit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook07.ipynb) | no | Run single-point and geometry-optimization calculations, interpret a dipole moment and an electrostatic potential surface, and map a potential energy surface |
| 8 | Molecular mechanics with GAFF and OpenMM | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook08.ipynb) | no | Parameterize a molecule with GAFF from Python (ACPYPE), read every force constant and charge out of an OpenMM System, write the Amber energy function yourself and check it against OpenMM, then run the scans of Notebook 7 and see where a force field agrees with quantum mechanics and where it cannot |
| 9 | Building a simulation system | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook09.ipynb) | recommended | Turn a crystal structure (1AKI) into something a simulation can run: repair missing residues and hydrogens with PDBFixer, assign the Amber force field, verify the disulfides and the net charge, solvate in a periodic box, neutralise it, and watch the energy fall at every iteration of the minimisation |
| 10 | Equilibration and production | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook10.ipynb) | **yes** | Give that system motion: assign Maxwell–Boltzmann velocities, couple a thermostat and a barostat, equilibrate in NPT under a restraint schedule **you** decide, release the protein, and run production in strides that checkpoint to disk — so a lost Colab session costs one stride, not the whole run |
| 11 | Analysing the trajectory | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasim-ufv/BQI762_structural_bioinformatics/blob/main/notebook11.ipynb) | no | Measure the properties of Notebook 2 — radius of gyration, the catalytic distance, φ/ψ, secondary structure — on every frame instead of on one structure, so each number becomes a distribution; add RMSD and RMSF; compare the flexibility your simulation predicts with the one the crystallographer measured; and finish with the question that decides whether any of it counts: **was the run long enough?** |

Notebooks 9, 10 and 11 are one continuous piece of work: 9 builds the system, 10 runs it, 11
analyses the trajectory. Notebook 11 also closes a loop with Notebook 2, measuring the same
properties on a trajectory instead of a single structure. The others can be taken more
independently, but Notebook 1 teaches the mechanics that every later notebook assumes — do it
first even if you already know some Python.

---

## Before your first class (about 15 minutes)

1. **Sign in to a Google account** you are happy to use for coursework.
2. **Open Notebook 1** with the badge above. It will open in Colab in read-only mode.
3. **File → Save a copy in Drive.** You now have your own editable copy. Everything you do
   happens there.
4. **Create a folder in your Drive for this course.** The notebooks expect:

   ```
   My Drive/
     └── ENSINO/
         └── BQI762/
             ├── lesson01/
             ├── lesson02/
             ├── lesson03/
             ├── lesson04/
             ├── lesson05/
             ├── lesson06/
             ├── lesson07/
             ├── lesson08/
             ├── lesson09/
             ├── lesson10/
             └── lesson11/
   ```

   You do not have to create these by hand: each notebook creates its own folder on the first
   run. But you *do* need to know where your files are going — see
   [`drivepath`](#the-one-convention-you-must-know-drivepath).
5. **Run the first few cells of Notebook 1** to check that Drive mounts and that `!nvidia-smi`
   reports a GPU when you ask for one. If that works, you are ready.

---

## How to work with these notebooks

**This repository is the reference version.** The notebooks here are the ones we teach from.
They are stored **without any saved output**, on purpose: the results are for you to produce,
not to read. An empty notebook that fills up as you run it is the whole point of the exercise.

The workflow for every class is the same:

1. Open the notebook **from the badge in this README**, so you always get the current version
   (bugs get fixed; your old copy will not have the fix).
2. **File → Save a copy in Drive.** Rename it something like
   `notebook02_<your-name>.ipynb`.
3. Work in your copy. Break it, edit it, add cells, write notes in it. That is what it is for.
4. Keep your copy. Most notebooks end with an exercise that asks you to hand it in.

> **Never edit the repository version and never ask for it back.** If your own copy stops
> working, throw it away and take a fresh copy from the badge. Nothing here is precious.

---

## Every notebook opens the same way

All eleven notebooks begin with the same two sections, in the same order, with the same cells:

1. **Installing the software** — whatever that lesson needs.
2. **Connecting Google Drive** — two cells: mount the Drive, then define `drivepath` and move into it.

The install cells share two helper functions, written out in full in every notebook so you can read them:

- **`run("...")`** runs a shell command and prints `OK` or `FAIL` for it, showing the last lines of the error only when something went wrong. Installing with `!pip install` prints hundreds of lines in which a failure is easy to miss.
- **`check(packages=[...], commands=[...])`** then confirms what actually arrived. An install cell that finishes quietly having installed nothing is the worst kind of failure, because the error surfaces ten cells later, far from its cause.

Notebook 1 is the exception: it uses the bare `!pip install` form, because explaining that form is part of the lesson.

That order is not arbitrary. An install can restart the Colab runtime, and a restart undoes the Drive mount — so installing first saves you from mounting twice.

You practise this once in Notebook 1, where it is explained line by line, and from then on it is the same ritual every week. If a notebook ever misbehaves, running those first cells again from the top is the first thing to try.

## How a Colab notebook actually works

If this is your first notebook, these five facts explain almost every confusing thing that
will happen to you.

**1. A notebook is a list of cells, and you run them in order.**
`Shift + Enter` runs the cell you are on and moves to the next. **Runtime → Run all** runs the
whole notebook from the top. The `[ ]` to the left of a cell becomes `[*]` while it is running
and `[7]` when it is done — the number tells you the order in which cells were actually run,
which is not necessarily the order they appear on screen.

**2. The cells share one memory.**
A variable created in one cell exists in every cell afterwards. This is why order matters: if
you skip the cell that defines `drivepath` and run the one that uses it, you get
`NameError: name 'drivepath' is not defined`. The fix is almost always "go back and run the
cells above".

**3. The computer you are using is rented, and it goes away.**
Colab gives you a virtual machine somewhere in a Google data centre. It disconnects after a
period of inactivity, and everything in its memory is lost: your variables, your imported
libraries, your installed packages. The code in the notebook survives, because that is saved in
your Drive. When this happens you re-run the notebook from the top. This is normal, not a
failure.

Notebook 10 is the one place where this would really cost you, because a production run takes
hours. That is why it writes a complete restart file at the end of every stride: when the
session dies, you re-run the production cell and it continues from the last finished stride
instead of starting again.

**4. Files written to `/content` disappear with the machine. Files written to your Drive do not.**
That is the whole reason the notebooks mount your Google Drive and write their results there.
Large downloads (the gnina binary, the AlphaFold2 parameters, P2Rank) deliberately stay in
`/content`, because they are re-downloaded in minutes and would otherwise fill your Drive.
Notebook 4 is the one place where this matters enough to be spelled out: AlphaFold2's
parameters are about 4 GB, so that notebook writes its results to Drive without ever
changing the working directory.

**5. Installing takes minutes, and sometimes restarts the kernel.**
Notebooks 5 and 6 install Conda inside Colab (via `condacolab`), and that **restarts the
runtime on purpose**. You will see a message saying the session crashed or restarted. It did
not crash — carry on with the next cell. After a restart you must re-run any cell that defines
a variable you still need.

### Asking for a GPU

Notebooks 4, 5 and 10 want a GPU, and Notebook 9 is much faster with one. Colab gives you a
CPU by default:

> **Runtime → Change runtime type → Hardware accelerator → T4 GPU → Save**

The runtime reconnects, so you start again from the top. Notebook 1 shows you how to check
with `!nvidia-smi`. GPU time on the free tier is limited; if you are refused one, Notebook 5
still runs on the CPU (just slower), while Notebooks 4 and 10 really do need one — Notebook 10
reports its throughput in ns/day, and on a CPU you will see what the difference costs.
Notebook 11 needs no GPU at all, and does not even install OpenMM: analysis is cheap compared
with the simulation that produced the data.

---

## The one convention you must know: `drivepath`

Every notebook defines a single variable near the top:

```python
drivepath = "/content/drive/MyDrive/ENSINO/BQI762/lesson02"
os.makedirs(drivepath, exist_ok=True)
```

`drivepath` is **the folder on your Google Drive where that lesson writes its files** —
downloaded structures, prepared receptors, docking poses, plots, optimized geometries,
trajectories. It is the same name in all eleven notebooks, so once you understand it in
Notebook 1 you understand it everywhere.

If you prefer a different folder, change that one line; everything downstream follows it. If a
cell fails with `FileNotFoundError` on a path under `/content/drive`, the cause is almost
always that Drive was not mounted, or that `drivepath` points somewhere that does not exist.

**Notebook 10 reads from `lesson09` as well as writing to `lesson10`**, because it starts from
the system Notebook 9 prepared. Its Section 3 copies three files across — `minimized.pdb`,
`system.xml` and `state.xml` — rather than reading them in place, so that `lesson10` is
self-contained and re-running Notebook 9 later cannot silently change what Notebook 10 ran on.
Notebook 11 does the same thing one step further along, copying `equilibrated.pdb` and the
`production_*.dcd` files out of `lesson10`.

---

## Exercises

Notebooks 2 to 11 end with an exercise and a blank cell that says
*"Write your interpretation here"*.

**Take that cell seriously.** Reporting a number is the easy half of computational chemistry;
saying what it means, and what it does not mean, is the half that matters. Being right is not
the point — keeping an honest record of your reasoning is. A good answer says what you
computed, what you expected, what you actually got, and what you think explains the
difference.

---

## When something goes wrong

Read the **last line** of a Python error first — that is the one that names the problem. Then
check this table.

| What you see | What it means | What to do |
|---|---|---|
| `NameError: name 'x' is not defined` | A cell that creates `x` has not run in this session | Re-run the cells above, or the whole notebook from the top |
| "Your session crashed" right after a `condacolab` cell | Expected: installing Conda restarts the kernel on purpose | Carry on with the next cell |
| `ModuleNotFoundError` for something you installed | The runtime restarted and lost the install | Re-run the install cell, then the imports |
| `FileNotFoundError` on a `/content/drive/...` path | Drive is not mounted, or `drivepath` is wrong | Re-run the Drive-mount cell; check the folder exists in your Drive |
| `returned non-zero exit status 127` (Notebook 5) | A program could not start because a shared library is missing | Re-run the cell *"Make gnina runnable and test it"* — it rebuilds `GNINA_ENV`, which is lost on every restart |
| `FileNotFoundError: Could not find ...cluster_1_model_1.pdb` (Notebook 6) | HADDOCK3 compresses every model to `.pdb.gz` when a module finishes, and deletes the original | Re-run Section 9 before Section 10: it defines `model_file()`, which finds the `.gz` and unpacks it |
| `[FAIL] NOT a whole number` in Notebook 9, Section 6 | A residue was matched to a force-field template it does not fit — usually a cysteine with the wrong hydrogen | Read the atom list the cell prints and go back to Section 5. Do not continue: the charge error survives into the solvated box |
| `the system is not neutral` in Notebook 9, Section 9 | The same problem, caught later: `addSolvent` rounds a fractional solute charge when it counts counterions, and the rounding error is left in the box | Same fix. The diagnosis printed by Section 6 is the one that names the residue |
| The minimisation stops early in Notebook 9 | It converged: the forces fell below `tolerance` before the iteration limit | Nothing is wrong. Asking for more iterations will not change the result; lowering the tolerance will |
| Notebook 10 says "all strides are already done" | The production run finished, or an old run left its files in `lesson10` | Raise `n_strides`, or delete the `production_*.xml` files to run it again |
| A Notebook 10 stride is interrupted | A `.dcd` without its `.xml` is an unfinished stride | Just re-run the production cell. A stride only counts as finished when its `.xml` exists, so the interrupted one is redone |
| Every time axis in Notebook 11 looks wrong | The frame interval read from the DCD header disagrees with the `save_every_ps` you used in Notebook 10 | Set `frame_interval_ps` in Section 4 by hand; everything downstream follows it |
| Notebook 11 runs out of memory in Section 11 | The RMSF cell holds every atom of every loaded frame at once, to align them | Lower `rmsf_n_frames`. The cell prints its own memory estimate before it starts |
| DSSP in Notebook 11 takes forever | It works out the hydrogen-bonding pattern of every residue in every frame | Lower `dssp_n_frames`; a couple of hundred frames is enough for the picture |
| `nvidia-smi: command not found` | No GPU attached to this runtime | Runtime → Change runtime type → T4 GPU, then run from the top |
| A cell runs forever | Usually a large download, a long optimization, or a production run | Check the progress bar; the install cells of Notebooks 5 and 6 legitimately take 5–10 minutes, and Notebook 10 reports how much time it has left |
| A 3D viewer shows an empty box | The structure file was not written, or was read with the wrong format | Re-run the cell that creates the file and check it appears in your Drive folder |
| Everything is broken and you do not know why | It happens | **Runtime → Disconnect and delete runtime**, then Run all from the top. This solves a surprising fraction of problems |

If none of that helps, bring the **full error message** to class — not a screenshot of the
last line, the whole traceback.

---

## Software used, and what to cite

If you use any of these in your own work, cite them. Every project page below tells you how.

| Tool | Used in | Project page |
|---|---|---|
| [MDAnalysis](https://www.mdanalysis.org) | 1, 2, 3, 10, 11 | https://www.mdanalysis.org/pages/citations/ |
| [py3Dmol / 3Dmol.js](https://3dmol.csb.pitt.edu) | all | https://3dmol.csb.pitt.edu |
| [ColabFold](https://github.com/sokrypton/ColabFold) | 4 | [Nature Methods, 2022](https://www.nature.com/articles/s41592-022-01488-1) |
| [AlphaFold2](https://github.com/google-deepmind/alphafold) | 4 | [Nature, 2021](https://www.nature.com/articles/s41586-021-03819-2) |
| [Gnina](https://github.com/gnina/gnina) | 5 | GNINA 1.3, *J. Cheminform.*, 2025 |
| [P2Rank](https://github.com/rdk/p2rank) | 5 | https://github.com/rdk/p2rank |
| [PoseBusters](https://github.com/maabuu/posebusters) | 5 | [10.1039/D3SC04185A](https://doi.org/10.1039/D3SC04185A) |
| [OpenMM](https://openmm.org) | 5, 8, 9, 10 | https://openmm.org |
| [PDBFixer](https://github.com/openmm/pdbfixer) | 5, 9 | https://github.com/openmm/pdbfixer |
| [RDKit](https://www.rdkit.org) | 5, 7, 8 | https://www.rdkit.org |
| [Psi4](https://psicode.org) | 7 | https://psicode.org |
| [ACPYPE](https://github.com/alanwilter/acpype) (the Python interface to GAFF; bundles AmberTools) | 8 | [*BMC Res. Notes*, 2012](https://doi.org/10.1186/1756-0500-5-367) |
| [AmberTools](https://ambermd.org/AmberTools.php) (antechamber, parmchk2, tleap) | 8 | https://ambermd.org/cite_amber.php |
| GAFF2, the General Amber Force Field | 8 | [*J. Comput. Chem.*, 2004](https://doi.org/10.1002/jcc.20035) |
| Amber ff14SB protein force field (as amber14-all.xml) | 9, 10 | [*J. Chem. Theory Comput.*, 2015](https://doi.org/10.1021/acs.jctc.5b00255) |
| TIP3P water model | 9, 10 | [*J. Chem. Phys.*, 1983](https://doi.org/10.1063/1.445869) |
| Particle Mesh Ewald | 9, 10 | [*J. Chem. Phys.*, 1993](https://doi.org/10.1063/1.464397) |
| DSSP, the secondary-structure assignment | 2, 11 | [*Biopolymers*, 1983](https://doi.org/10.1002/bip.360221211) |
| [SciPy](https://scipy.org) | 8 | https://scipy.org/citing-scipy/ |
| [HADDOCK3](https://github.com/haddocking/haddock3) | 6 | https://www.bonvinlab.org/haddock3/ |
| [CNS](http://cns-online.org) (engine used by HADDOCK3) | 6 | free for non-profit use only |
| [pdb-tools](https://github.com/haddocking/pdb-tools) | 6 | https://github.com/haddocking/pdb-tools |
| [PRODIGY](https://github.com/haddocking/prodigy) | 6 | https://github.com/haddocking/prodigy |

Structures come from the [RCSB Protein Data Bank](https://www.rcsb.org). Notebook 5 is adapted
from **Cloud-Bind** (Pablo R. Arantes, Conrado Pedebos, Rodrigo Ligabue-Braun). The
equilibration and stride design of Notebook 10 follows
**[Making it Rain](https://pablo-arantes.github.io/making-it-rain/)**.

---

## A short glossary

Terms that will come up before they are formally defined.

- **PDB entry** — an experimentally determined structure, identified by a four-character code
  (`1AKI`). It is a model fitted to data, not a photograph: it has a resolution, it may have
  missing atoms, and it never has hydrogens from X-ray diffraction.
- **Topology vs. coordinates** — *what* the atoms are (names, residues, bonds, charges) vs.
  *where* they are. MDAnalysis keeps both in a `Universe`.
- **Force field (MM)** — a classical, empirical description of molecular energy: balls on
  springs with electrostatics. Fast, and blind to electrons.
- **Quantum mechanics (QM)** — solving (approximately) for the electrons themselves. Thousands
  of times more expensive, and the only way to get properties that are electronic in nature.
- **Basis set** — the set of functions used to build molecular orbitals. Bigger is more
  accurate and more expensive; `6-31G(d)` is a reasonable teaching compromise.
- **Geometry optimization** — moving the atoms downhill in energy until the forces vanish. It
  finds *a* minimum, not necessarily *the* minimum.
- **Dihedral (torsion) angle** — the rotation about a bond, defined by four atoms. The
  coordinate that conformational preference lives in.
- **RMSD** — root-mean-square deviation: one number for how different two structures are, in Å.
  It compares positions, so the structures must be superposed first, and what you superpose on
  is part of the measurement.
- **RMSF** — root-mean-square *fluctuation*: one number per residue for how much it moved about
  its own average position. RMSD is one number per frame; RMSF is one number per residue.
- **B-factor** — the crystallographer's measure of how smeared out an atom's electron density
  is. Part of it is thermal motion, so it can be turned into an equivalent RMSF and compared
  with a simulation — a prediction against an independent measurement, with nothing fitted.
- **DSSP** — the standard algorithm for assigning secondary structure from backbone geometry
  and hydrogen bonding. It is a definition applied to coordinates, not an observation.
- **Block averaging** — the way to put an error bar on an average over a trajectory.
  Consecutive frames are correlated, so the usual standard error is wrong, usually by a lot;
  averaging within blocks of increasing length and watching where the estimate levels off
  gives the honest number.
- **Docking score** — a heuristic number fitted to rank poses. **It is not a binding free
  energy**, and you should never report it as one.
- **MSA** — multiple sequence alignment. For AlphaFold2 it is the most important input by far:
  the evolutionary signal is where the structural information comes from.
- **AIR (ambiguous interaction restraint)** — HADDOCK's way of writing down a vague experimental result: *some* atom of this residue should touch *some* atom of the partner's interface. It is how mutagenesis or NMR data become geometry.
- **CAPRI classes / DockQ** — the community standard for grading a docking model against the experimental complex. DockQ puts Fnat, i-RMSD and l-RMSD into one number from 0 to 1: below 0.23 Incorrect, then Acceptable, Medium, and High above 0.80.
- **pLDDT / PAE** — AlphaFold2's two confidence measures: per-residue local confidence, and
  pairwise confidence in the relative position of two residues. A structure can score well on
  one and badly on the other.
- **Periodic boundary conditions** — the simulation box is tiled infinitely in all directions,
  so a molecule leaving one face re-enters through the opposite one. It removes surface
  effects, at the price of giving the protein copies of itself as neighbours — which is why the
  box padding has to exceed the interaction cutoff.
- **PME (Particle Mesh Ewald)** — the way the infinite electrostatic lattice sum is computed:
  a short-range part summed directly and a long-range part summed on a grid in Fourier space.
  Simply truncating electrostatics at the cutoff is an older approximation with well-documented
  artefacts.
- **Ensemble: NVE, NVT, NPT** — which quantities are held fixed. NVE conserves energy; NVT adds
  a thermostat and fixes the temperature; NPT adds a barostat as well and fixes the pressure,
  letting the box volume — and therefore the density — find its own value.
- **Thermostat / barostat** — the machinery that fixes T and P. A Langevin thermostat adds
  friction and random kicks to every particle; a Monte Carlo barostat is not a force at all,
  but proposes changes to the box volume and accepts or rejects them.
- **Position restraint** — a spring from an atom to a fixed point in space, used to hold the
  solute still while the solvent equilibrates around it. Not a constraint: the atom still
  moves, it just pays an energy penalty for moving.
- **Constraint** — a bond length held exactly fixed, usually every bond to hydrogen. It removes
  the fastest motion in the system and buys a 2 fs timestep instead of 0.5 fs — and it removes
  one degree of freedom each, which you must subtract before computing a temperature.
- **State vs. System (OpenMM)** — the `System` is the physics (every parameter, every force)
  and does not change during a run; the `State` is the configuration (positions, **velocities**,
  box vectors) and changes every step. Restarting from coordinates alone throws the velocities
  away and gives you a different trajectory.
- **Stride** — a slice of a production run that ends by writing a complete `State` to disk.
  Bookkeeping, not physics: there is no thermodynamic meaning to a stride boundary, and the
  strides join into one continuous trajectory.

---

## License and contact

Teaching material of **LaSIM**, Departamento de Bioquímica e Biologia Molecular, Universidade
Federal de Viçosa. You are welcome to reuse and adapt it; please keep the attribution and cite
the underlying software.

Problems with a notebook — a cell that fails, a link that is dead, an explanation that does not
explain — are best reported as an
[issue](https://github.com/lasim-ufv/BQI762_structural_bioinformatics/issues), with the full
error message and the notebook number.
