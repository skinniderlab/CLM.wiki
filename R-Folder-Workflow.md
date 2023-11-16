# Preprocessing :white_check_mark:

## Raw data

gdb13.1M.freq.ll.smi
GDB-13, File with 1M smiles, from [https://zenodo.org/records/7041051](https://zenodo.org/records/7041051)

chembl_28_smiles.txt
1.86M smiles (from Michael - source unknown)

gdb13_smiles.txt
2M smiles (from Michael - source unknown)

4 datasets referred to as "Prior" datasets

COCONUT
407K lines (source unknown)

FooDB
69K lines (source unknown)

LOTUS
276K lines (source unknown)

NORMAN
65K lines (source unknown)

### 1) write-smiles-<COCONUT/FooDB/LOTUS/NORMAN>.R

Goes from
```
└── prior
    ├── COCONUT
    │   └── COCONUT_DB.smi.gz
    ├── FooDB
    │   └── Compound.json.gz
    ├── LOTUS
    │   └── LOTUS_DB.smi.gz
    ├── NORMAN
        └── NORMANSusDat_20Nov2019_wExpoHaz.csv.gz
```
to
```
└── prior
    ├── COCONUT
    │   └── COCONUT_DB.smi.gz
    ├── FooDB
    │   └── Compound.json.gz
    ├── LOTUS
    │   └── LOTUS_DB.smi.gz
    ├── NORMAN
    │   └── NORMANSusDat_20Nov2019_wExpoHaz.csv.gz
    └── raw
        ├── COCONUT.txt
        ├── FooDB.txt
        ├── LOTUS.txt
        └── NORMAN.txt
```
by unzipping the input files.

### 2) outer-preprocess-prior-datasets.R

Goes from files in `/data/prior/raw/*.txt` to

```
data/prior/inputs/train-database=COCONUT-representation=SMILES-enum_factor=0-sample_idx=1-k=10-cv_fold=8.csv
data/prior/inputs/test-database=COCONUT-representation=SMILES-enum_factor=0-sample_idx=1-k=10-cv_fold=8.csv
data/prior/inputs/train-database=COCONUT-representation=SMILES-enum_factor=0-sample_idx=1-k=10-cv_fold=8.vocabulary
...
```

Creates `sh/grids/preprocess-prior-datasets.txt` with columns:
```
database (COCONUT/FooDB/LOTUS/NORMAN)
representation (SELFIES/SMILES)
enum_factor = 0 (no data augmentation)
sample_idx = 1            <--- this sets the random seed for the whole process.
k = 10                    <-- k for k-fold validation
cv_fold = 1..10           <-- which fold to use for testing? (for this instance of the run)

input_file                <-- input
train_file                <-- output
test_file                 <-- output
vocab_file                <-- output
```

4 * 2 * 1 * 1 * 1 * 10 = 80 combos are created.

Each is passed to an instance of:
```
python python/inner-preprocess-prior-datasets.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --sample_idx $sample_idx \
  --k $k \
  --cv_fold $cv_fold \
  --input_file $input_file \
  --train_file $train_file \   <--- created
  --test_file $test_file \     <--- created
  --vocab_file $vocab_file     <--- created
```

#### inner-preprocess-prior-datasets.py

This python script reads the input smiles file, and:
  - uses `RDKit` to convert them to molecules.
  - Remove solvents and ions have max 'hac' heavy atoms.
  - Consider only molecules that have 1 of 10 "valid" atoms.
  - uses a publicly available [SMILES enumerator](https://github.com/EBjerrum/SMILES-enumeration) to intelligently randomize and augment these smiles to satisfy `enum_factor`.
  - If the passed in "representation" is "SELFIES", uses the `selfies` package to convert these smiles to selfies.
  - Create a vocabulary for these smiles or selfies (for smiles this is a series of nested regular expression splits, for selfies the `selfies` package has functionality for this).
  - Write out the test+train smiles/selfies and corresponding vocabulary to `.smi` and `.vocab` files respectively.

### 3) outer-create-training-sets.R

Step responsible for generating training files for ChEMBL/GDB13, like:
```
data/training_sets/input-database=ChEMBL-representation=SELFIES-enum_factor=0-n_molecules=1e+05-min_tc=0.1-sample_idx=6-n_steps=4.smi
data/training_sets/input-database=ChEMBL-representation=SELFIES-enum_factor=0-n_molecules=1e+05-min_tc=0.1-sample_idx=6-n_steps=4.vocabulary
...
```

Creates `sh/grids/create-training-sets.txt` with columns:
```
database (ChEMBL/GDB13)
representation (SELFIES/SMILES)
enum_factor (0/10/30)
n_molecules (3e4, 1e5, 3e5)
min_tc (0, 0.05, 0.1, 0.15)
sample_idx (1..10)             <--- this is essentially a random seed for the whole process.

output_file (path to output .smi file - name determined by all inputs)
vocab_file (path to output .vocab file - name same as <output_file> but with extension .vocab)
```

180 combos are created. We would normally have 2 * 2 * 3 * 3 * 4 * 10 = 1440 samples, but we only keep the ones that are at most one value "away" from the following defaults (for each of the these `sample_idx` iterates from 1 to 10).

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
```

#### inner-create-training-sets.py

Each of the "database"s corresponds to files:
```
ChEMBL -> /Genomics/skinniderlab/invalid-smiles-analysis/ChEMBL/chembl_28_smiles.txt

GDB13 -> /Genomics/skinniderlab/invalid-smiles-analysis/GDB-13/gdb13_smiles.txt
```

This python script reads the input smiles file, and:
  - uses `RDKit` to convert them to molecules.
  - tries `max_tries` times (100) to take a random smile out of this, and use "Tanimoto coefficients" of "fingerprint similarity" (RDKit functionality) of other molecules to this one, and filters these by `min_tc`. Tries to get `n_molecules` this way (error out if this can't be done).
  - uses a publicly available [SMILES enumerator](https://github.com/EBjerrum/SMILES-enumeration) to intelligently randomize and augment these smiles to satisfy `enum_factor`.
  - If the passed in "representation" is "SELFIES", uses the `selfies` package to convert these smiles to selfies.
  - Create a vocabulary for these smiles or selfies (for smiles this is a series of nested regular expression splits, for selfies the `selfies` package has functionality for this).
  - Write out the smiles/selfies and corresponding vocabulary to `.smi` and `.vocab` files respectively.

### 4) outer-preprocess-gdb13-sample.R

Step responsible to go from:
```
data/GDB13/gdb13.1M.freq.ll.smi
```
to files like:
```
data/GDB13/inputs/gdb13-1M-representation=SELFIES-enum_factor=0.csv 
...
```

Creates `sh/grids/preprocess-gdb13-sample.txt` with columns:
```
representation (SELFIES/SMILES)
enum_factor = 0 (no data augmentation)

input_file                <-- input
output_file               <-- output
vocab_file                <-- output
```

2 * 1 = 2 combos are created.

Each is passed to an instance of:
```
python python/preprocess-gdb13-sample.py \
  --representation $representation \
  --enum_factor $enum_factor \
  --input_file $input_file \          <-  gdb13.1M.freq.ll.smi file with 1M smiles
  --output_file $output_file \        <-- created
  --vocab_file $vocab_file            <-- created
```

#### preprocess-gdb13-sample.py

TODO

# train-models :white_check_mark:

## RNN

Done for ChEMBL/GDB13 datasets.

Goes from:
```
data/training_sets/<long_filename_with_params_in_filename>.smi
data/training_sets/<long_filename_with_params_in_filename>.vocab
...
```
to
```
data/models/<long_filename_with_params_in_filename>/SMILES.smi
data/models/<long_filename_with_params_in_filename>/model.pt
data/models/<long_filename_with_params_in_filename>/loss.csv
data/models/<long_filename_with_params_in_filename>/timing.csv
```

Calls
```
python python/inner-train-models-RNN.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --n_molecules $n_molecules \
  --min_tc $min_tc \
  --sample_idx $sample_idx \
  --rnn_type $rnn_type \
  --embedding_size $embedding_size \
  --hidden_size $hidden_size \
  --n_layers $n_layers \
  --dropout $dropout \
  --batch_size $batch_size \
  --learning_rate $learning_rate \
  --max_epochs $max_epochs \
  --patience $patience \
  --log_every_steps $log_every_steps \
  --log_every_epochs $log_every_epochs \
  --sample_mols $sample_mols \
  --input_file $input_file \        <-- input
  --vocab_file $vocab_file \        <-- input
  --smiles_file $smiles_file \      <-- output
  --model_file $model_file \        <-- output
  --loss_file $loss_file \          <-- output
  --time_file $time_file            <-- output
```

## Transformer

Done for ChEMBL dataset (no GDB13).

Same as the `RNN` case.

Goes from:
```
data/training_sets/<long_filename_with_params_in_filename>.smi
data/training_sets/<long_filename_with_params_in_filename>.vocab
...
```
to
```
data/models/<long_filename_with_params_in_filename>/SMILES.smi
data/models/<long_filename_with_params_in_filename>/model.pt
data/models/<long_filename_with_params_in_filename>/loss.csv
data/models/<long_filename_with_params_in_filename>/timing.csv
```
but `<long_filename_with_params_in_filename>` has `rnn_type=LSTM` somewhere in it.

# calculate-outcomes :white_check_mark:

## calculate-outcomes-<RNN/transformer>

For the `ChEMBL` and `GDB13` datasets (and for both `SMILES` and `SELFIES`), and for a bunch of parameters (essentially going through all the param combos that were used in the `train-models` step), go from

```
data/training_sets/<long_filename_with_params_in_filename>.smi
data/models/<long_filename_with_params_in_filename>/SMILES.smi
data/models/<long_filename_with_params_in_filename>/timing.csv
```
to
```
data/outcomes/<long_filename_with_params_in_filename>/outcomes.csv
```

Calls:
```
python python/inner-calculate-outcomes.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --n_molecules $n_molecules \
  --min_tc $min_tc \
  --sample_idx $sample_idx \
  --rnn_type $rnn_type \
  --embedding_size $embedding_size \
  --hidden_size $hidden_size \
  --n_layers $n_layers \
  --dropout $dropout \
  --batch_size $batch_size \
  --learning_rate $learning_rate \
  --max_orig_mols $max_orig_mols \
  --max_sampled_mols $max_sampled_mols \
  --train_file $train_file \
  --sampled_file $sampled_file \
  --time_file $time_file \
  --output_file $output_file
```

## summarise-calculate-outcomes-<RNN/transformer>

Summarizes data for further R use. Goes from:
```
data/outcomes/<long_filename_with_params_in_filename>/outcomes.csv
```
to
```
data/summary/calculate-outcomes/calculate-outcomes-<RNN/transformer>.rds
```

# sample-molecules :white_check_mark:

Has parallel implementations for `RNN/transformer` case. We'll only talk about `RNN` here.

## outer-sample-molecules

For all parameter combinations that were trained,

Goes from:
```
data/training_sets/<long_filename_with_params_in_filename>.smi
data/training_sets/<long_filename_with_params_in_filename>.vocab
data/models/<long_filename_with_params_in_filename>/model.pt
data/models/<long_filename_with_params_in_filename>/timing.csv
```
to
```
data/sample/<long_filename_with_params_in_filename>/sample-1.csv
data/sample/<long_filename_with_params_in_filename>/time-1.csv
data/sample/<long_filename_with_params_in_filename>.nvstat
```

Calls
```
python python/inner-sample-molecules-RNN.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --n_molecules $n_molecules \
  --min_tc $min_tc \
  --sample_idx $sample_idx \
  --rnn_type $rnn_type \
  --embedding_size $embedding_size \
  --hidden_size $hidden_size \
  --n_layers $n_layers \
  --dropout $dropout \
  --batch_size $batch_size \
  --learning_rate $learning_rate \
  --mol_sample_idx $mol_sample_idx \
  --sample_mols $sample_mols \
  --input_file $input_file \
  --vocab_file $vocab_file \
  --model_file $model_file \
  --check_file $check_file \
  --output_file $output_file \
  --time_file $time_file \
  --nvstat_file $nvstat_file
```

## outer-parse-valid-SMILES

Goes from
```
data/sample/<long_filename_with_params_in_filename>/sample-1.csv
data/training_sets/<long_filename_with_params_in_filename>.vocab
data/sample/<long_filename_with_params_in_filename>/time-1.csv
```
to
```
data/sample/<long_filename_with_params_in_filename>/sample-1-valid.csv
data/sample/<long_filename_with_params_in_filename>/sample-1-valid-time.csv
```

Calls
```
python python/inner-parse-valid-SMILES.py \
  --database $database \
  --representation $representation \
  --enum_factor $enum_factor \
  --n_molecules $n_molecules \
  --min_tc $min_tc \
  --sample_idx $sample_idx \
  --rnn_type $rnn_type \
  --embedding_size $embedding_size \
  --hidden_size $hidden_size \
  --n_layers $n_layers \
  --dropout $dropout \
  --batch_size $batch_size \
  --learning_rate $learning_rate \
  --mol_sample_idx $mol_sample_idx \
  --max_mols $max_mols \
  --vocab_file $vocab_file \
  --input_file $input_file \
  --check_file $check_file \
  --output_file $output_file \
  --time_file $time_file
done
```

## outer-consolidate-transformer-samples

Goes from
```
data/training_sets/<long_filename_with_params_in_filename>.vocab
data/sample/<long_filename_with_params_in_filename>/sample-$.csv
data/sample/<long_filename_with_params_in_filename>/time-$.csv
```
(where `$` is wildcard from 1 to n)

to
```
data/sample/<long_filename_with_params_in_filename>/sample-0.csv
```
The "inner" file in this case is also an R script that simply concatenates all `sample-$` files together.

## outer-write-valid-by-decile

Goes from
```
data/sample/<long_filename_with_params_in_filename>/sample-1-valid.csv
data/sample/<long_filename_with_params_in_filename>/sample-1-valid-time.csv
```
to
```
data/valid_by_decile/<long_filename_with_params_in_filename>__sample-1-valid-deciles.csv
```

Calls an inner R script.
The input "valid" files have columns:
'loss', 'smiles', 'tokens', 'msg', 'error'
We filter out rows where `msg` is not `valid`, group rows by `ntile(loss, n = 10)`, and calculate the mean/median of `loss`, as well as the mean of `valid`, and dump these statistics in the output csv file.

## summarise-write-valid-by-decile

Open all the `data/valid_by_decile/*deciles.csv` files and write out summary information to `data/summary/sample-molecules/valid-by-decile.rds`.

## outer-calculate-effect-sizes

Goes from
```
data/sample/<long_filename_with_params_in_filename>/sample-1-valid.csv
data/sample/<long_filename_with_params_in_filename>/sample-1-valid-time.csv
```
to
```
data/parse-valid-smiles/<long_filename_with_params_in_filename>__sample-1-valid-effect.csv
data/parse-valid-smiles/<long_filename_with_params_in_filename>__sample-1-valid-freqs.csv
```

Calls an inner R script:

The script seems to want to read a `plot-calculate-effect-sizes.txt` (which no step creates) instead of `calculate-effect-sizes.txt` (which the outer script here creates). This is probably an error and the filenames got messed up in the past.

The "valid" file input (`sample-1-valid.csv`) has columns:
'loss', 'smiles', 'tokens', 'msg', 'error'
For each of the rows, we calculate the [Cohen's D](https://www.statology.org/cohens-d-in-r/) statistic between the 2 groups - valid/invalid (depending on whether "valid" appears in the `msg` column). This gets written to the `-effect.csv` file.

We also save a table with the "total proportion of each error" (What this means remains to be investigated - look in `inner-calculate-effect-sizes.R`) - in the `-freqs.csv` file.

## summarise-calculate-effect-sizes

Look at all the different:
```
data/parse-valid-smiles/*effect.csv
data/parse-valid-smiles/*freqs.csv
```

and create a summary R object `data/summary/sample-molecules/parse-valid-SMILES-RNN.rds` which has the `effects` and `freqs` data.

# break-SELFIES :x:

## outer-parse-valid-SELFIES

Both `RNN` and `transformer` versions here.

For both `ChEMBL`/`GDB13` datasets and for the `SELFIES` representation, goes through the `sample-1.csv` files created in the `sample-molecules` step and pass them on to the inner `inner-parse-valid-SELFIES.py` script, which uses the `selfies` module to determine which of these generated selfies are structurally viable (by passing certain constraints to the `selfies` module and checking its `stderr` as its trying to parse these out).

The inner file writes out:
```
data/sample/<long_filename_with_params_in_filename>/sample-1-constraints=<constraints>-valid.csv
data/sample/<long_filename_with_params_in_filename>/sample-1-constraints=<constraints>-invalid.csv
```

## outer-calculate-outcomes-<RNN/transformer>-SELFIES-valid.R

For all the `*-valid.csv` files generated above, passes them on to `inner-calculate-outcomes.py`. This inner file looks at the original smile file and the sampled smiles from `*-valid.csv` files and reports the outcomes in:
```
data/outcomes/<long_filename_with_params_in_filename>/outcomes-constraints=<constraints>.csv
```

# outcome-distrs :x:

# generalization :x:

# prior :x:

# timing :x:

Probably only in R (no inner python script)

# figures :x:

