# preprocess-gdb13-sample.py
--------------------------
```
Uses `argparse` to create a command line interface.
Builds the CLI based on a grid file (`preprocess-gdb13-sample.txt`). It contains parameters that will be added as command-line options.
Reads an input file specified by `args.input_file`, which contains SMILES strings. Converts SMILES string into a list. 
SMILES strings are converted to molecular representations using a function `clean_mols`.
Performs a series of cleaning operations on the molecules, including:
        1. Removing salts and solvents
        2. Neutralizing charges
        3. Removing invalid atoms based on a defined set of valid atomic symbols.
                  * Valid = ['Br', 'C', 'Cl', 'F', 'H', 'I', 'N', 'O', 'P', 'S']
Cleaned molecules are converted back to canonical SMILES strings.
```
Augmentation
```
Create enumerator of the smiles using the SmilesEnumerator class
         **(lines 92-107 almost exactly the same as the augment-SMILES)**
If specified (when `args.enum_factor > 0`), the script augments the SMILES strings by generating random permutations.
```
Conversion to SMILES
```
If the `args.representation` is set to 'SELFIES', it converts SMILES strings to SELFIES format.
Processed SMILES or SELFIES strings are written to an output file specified by `args.output_file`.
```
Writing to Vocabulary File
```
Generates a vocabulary from the processed strings and writes it to a file specified by `args.vocab_file`.
```

Functions used: 
1. [clean_mols](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#clean_molsmiles-representationsmiles-stereochemfalse)
2. [remove_salts_solvents](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#remove_salts_solventsmol-hac3)
3. [NeutraliseCharges](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#neutralisechargesmol-reactionsnone)


# preprocess-gdb13.py
(This is basically a subset of preprocess-gdb13-sample.py)
```
1. Reads SMILES string from the input file
2. Converts each SMILES string to molecules
3. Removes Salts/ Solvents
4. Removes Charges 
5. Converts back to canonical SMILES and append those to output file. 
```


Functions used: 
1. [clean_mols](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#clean_molsmiles-representationsmiles-stereochemfalse)
2. [remove_salts_solvents](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#remove_salts_solventsmol-hac3)
3. [NeutraliseCharges](https://github.com/vineetbansal/NPS-generation/wiki/Functions.py#neutralisechargesmol-reactionsnone)

# inner-train-models-RNN.py

```
Checks if CUDA is available on the system
    If true: sets the seeds for generating random numbers with PyTorch on all available GPUs
   (The steps above basically ensures that any randomness in the program behaves the same way every time its run, given the same input)

Creates a dataset (SelfiesDataset or SmilesDataset object) based on the availability of the Selfies file
Initialize a RNN model based on the provided command line argument.
Sets up a data loader that will provide batches of data from the dataset, shuffling the data, and collating (need to see how)
Initializes an Adam optimizer which will be used to update the model's weights during training
Initializes the early stopping mechanism with the given patience value
Implements a training loop for a machine learning model, implementing several functionalities such as:
              1. Batch Processing
              2. Loss Calculation
              3. Validation Loss
              4. Early Stopping
          * The following functionalities are in NPS_generation/train_models.py but not here (Gradient clipping, learning rate decay, logging, sampling)
Logs the final state of the training, recording the step at which the best model was found, and the corresponding loss value
           ** lines (148-153) from inner-train-models-RNN.py essentially the same as lines (272-277) from train_model.py
Loads a saved model's state dictionary from a file and applies it to the model
Samples a set of SMILES string from the trained model until the desired sample size is reached
           ** lines (159-168) from inner-train-models-RNN.py essentially the same as lines (280-289) from train_model.py
The program also keeps track of times taken for different functionality, such as: 
             1. Load Time 
             2. Train Time
             3. Sample Time
             4. Total Time
All of these times are logged into a csv file, the name of which is provided as a command line argument.
```


# inner-train-models-transfomer.py

Everything is the same as the inner-train-models-RNN.py. The only difference is that this script initializes a Transformer model instead of RNN. 

