# QM9_SVP2QZ

## Overview

QM9_SVP2QZ is a multi-functional and multi-basis-set quantum chemistry dataset providing Hamiltonian and density matrices for molecular structures from the QM9 dataset.

Electronic structure calculations were performed using three exchange–correlation functionals and three basis sets, resulting in nine distinct levels of density functional theory (DFT).

### Levels of Theory

| Exchange–correlation functional | def2-SVP | def2-TZVP | def2-QZVP |
|---|:---:|:---:|:---:|
| B3LYP5 | ✓ | ✓ | ✓ |
| PBE0 | ✓ | ✓ | ✓ |
| ωB97X-D4 | ✓ | ✓ | ✓ |

The dataset is intended to facilitate machine learning research on electronic structure prediction, cross-functional transferability, and basis-set transferability.

## Dataset Format

The dataset is distributed in Hierarchical Data Format version 5 (HDF5).

Data for different exchange–correlation functionals are stored separately. Each HDF5 file contains molecular structures and their associated electronic structure properties at the three basis-set levels.

The dataset is divided into independently accessible HDF5 files to facilitate selective downloading, efficient data loading, and large-scale data management.

Each molecular structure is identified by its original QM9 index, allowing corresponding structures to be matched across different functionals and basis sets.

## Database Structure

Each HDF5 file follows the hierarchical structure shown below:

```text
dataset_part_XXXXX.h5
├── indices
├── metadata/
└── molecules/
    ├── 000000000/
    │   ├── idx
    │   ├── atoms
    │   ├── pos
    │   ├── svp/
    │   │   ├── E
    │   │   ├── H
    │   │   ├── D
    │   │   ├── mo_energy
    │   │   └── mo_occ
    │   ├── svp_force/
    │   │   └── F
    │   ├── tzvp/
    │   ├── tzvp_force/
    │   ├── qzvp/
    │   └── qzvp_force/
    ├── 000000024/
    └── ...
```

The molecular geometry and atomic numbers are stored only once per molecular structure to avoid redundant storage across different basis sets.

Additional functional-specific properties and calculation metadata are retained when available.

### Data Fields

| Field | Description | Shape |
|---|---|---|
| `idx` | Original QM9 molecular index | Scalar |
| `atoms` | Atomic numbers | `(N_atoms,)` |
| `pos` | Cartesian atomic coordinates | `(N_atoms, 3)` |
| `E` | Total electronic energy | Scalar |
| `F` | Atomic forces | `(N_atoms, 3)` |
| `H` | Hamiltonian matrix in the atomic orbital basis | `(N_AO × (N_AO + 1) / 2,)` |
| `D` | Density matrix in the atomic orbital basis | `(N_AO × (N_AO + 1) / 2,)` |
| `mo_energy` | Molecular orbital energies | `(N_AO,)` |
| `mo_occ` | Molecular orbital occupation numbers | `(N_AO,)` |

Here, `N_atoms` denotes the number of atoms in a molecule, and `N_AO` denotes the number of atomic orbital basis functions.

## Matrix Storage Convention

To reduce storage requirements, the Hamiltonian (`H`) and density (`D`) matrices are symmetrized before storage. Only the upper-triangular elements, including the diagonal, are retained.

The triangular elements are flattened into a one-dimensional array in row-major order.

For example, a symmetric 4 × 4 matrix is stored in the following order:

```text
A00  A01  A02  A03
     A11  A12  A13
          A22  A23
               A33
```

The corresponding one-dimensional representation is:

```text
[A00, A01, A02, A03,
      A11, A12, A13,
           A22, A23,
                A33]
```

This ordering is equivalent to the indexing convention of `numpy.triu_indices`.

For an `N_AO × N_AO` matrix, the number of stored elements is:

```text
N_AO × (N_AO + 1) / 2
```

All Hamiltonian and density matrix elements retain double-precision floating-point representation (`float64`).

The original matrix dimensions and data types are recorded as HDF5 dataset attributes, allowing the full symmetric matrices to be reconstructed without ambiguity.

### Matrix Reconstruction

The following Python function reconstructs a full symmetric matrix from its stored upper-triangular representation:

```python
import numpy as np


def restore_matrix(packed, n):
    matrix = np.zeros((n, n), dtype=packed.dtype)

    i, j = np.triu_indices(n)

    matrix[i, j] = packed
    matrix[j, i] = packed

    return matrix
```

### Example: Loading Hamiltonian and Density Matrices

```python
import h5py
import numpy as np


def restore_matrix(dataset):
    packed = dataset[()]
    n = int(dataset.attrs["original_shape"][0])

    matrix = np.zeros((n, n), dtype=packed.dtype)
    i, j = np.triu_indices(n)

    matrix[i, j] = packed
    matrix[j, i] = packed

    return matrix


with h5py.File("dataset_part_00000.h5", "r") as f:
    idx = int(f["indices"][0])
    mol = f["molecules"][f"{idx:09d}"]

    atoms = mol["atoms"][()]
    pos = mol["pos"][()]

    H_svp = restore_matrix(mol["svp/H"])
    D_svp = restore_matrix(mol["svp/D"])

    H_tzvp = restore_matrix(mol["tzvp/H"])
    D_tzvp = restore_matrix(mol["tzvp/D"])

    H_qzvp = restore_matrix(mol["qzvp/H"])
    D_qzvp = restore_matrix(mol["qzvp/D"])
```

## Data Integrity

During database conversion, molecular indices are cross-checked across all three basis sets and their corresponding force datasets.

The stored Hamiltonian and density matrices are reconstructed and validated against their symmetrized source matrices. All other retained data fields are verified against the original data.

Only files that successfully pass the validation procedure are finalized for distribution.

## Dataset Download

The dataset is available as independently accessible
HDF5 files through GitHub Releases.

- [Download Dataset](https://github.com/garou14217/QM9_SVP2QZ/releases)
- [Latest Release](https://github.com/garou14217/QM9_SVP2QZ/releases/latest)
