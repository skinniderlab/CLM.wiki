### outer-create-training-sets.R

Creates `sh/grids/create-training-sets.txt` with columns:
```
database (ChEMBL/GDB13)
representation (SELFIES/SMILES)
enum_factor (0/10/30)
n_molecules (3e4, 1e5, 3e5)
min_tc (0, 0.05, 0.1, 0.15)
sample_idx (1..10)

output_file (path to output .smi file - name determined by all inputs)
vocab_file (path to output .vocab file - name same as <output_file> but with extension .vocab)
```

180 combos are created. We would normally have 2 * 2 * 3 * 3 * 4 * 10 = 1440 samples, but we only keep the ones that are at most one value "away" from the following defaults:

```
defaults = list(database = 'ChEMBL',
                representation = c('SMILES', 'SELFIES'),
                enum_factor = 0,
                n_molecules = 1e5,
                min_tc = 0)
```

Each is passed to an instance of:
```
python python/inner-create-training-sets.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --n_molecules $n_molecules \
  --min_tc $min_tc \
  --sample_idx $sample_idx \
  --output_file $output_file \
  --vocab_file $vocab_file
done
```

Each of the "database"s corresponds to files:

ChEMBL -> /Genomics/skinniderlab/invalid-smiles-analysis/ChEMBL/chembl_28_smiles.txt

GDB13 -> /Genomics/skinniderlab/invalid-smiles-analysis/GDB-13/gdb13_smiles.txt
