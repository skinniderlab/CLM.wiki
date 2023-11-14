### outer-create-training-sets.R

Creates `sh/grids/create-training-sets.txt` with columns:
```
database (ChEMBL/GDB13)
representation (SELFIES/SMILES)
enum_factor (0/10/30)
n_molecules (3e4, 1e5, 3e5)
min_tc (0, 0.05, 0.1, 0.15)
sample_idx (1..10)
output_file (path to output .smi file)
vocab_file (path to output .vocab file)
```