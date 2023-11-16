```
I. Preprocessing

1) Take the 4 prior datasets and create clean+augmented training/testing smiles (with vocabulary files for training).
2) Take the GDB13 1M "sample" file and create clean+augmented training smiles (with vocabulary).
3) Take the 2 training datasets (ChEMBL/GDB13) and create clean+augmented training smiles (with vocabulary).
  a) Fingerprint similarity is used to get sufficient training samples.

Both SMILES and SELFIES "representations" are generated in each case.

II. Training (RNN+Transformer)

  1) Train the model using the passed-in parameters, and save the `model.pt`/sampled smiles/loss/timing info.

III. Evaluate Trained Models

  1) Calculate metrics on generated smiles/selfies:
    a) Distribution distance metrics between the input smiles/selfies and the generated ones.
    b) Chemical/Structural descriptors of generated smiles/selfies.

IV. Sample molecules from trained models
  1) Generate CSV file(s) from pre-trained models.
  2) Find out which ones of these are valid/invalid:
    a) For SMILES, use the `RDKit` module to try to create molecules out of the smiles.
    b) For SELFIES, use the `selfies` module (with possible constraints) to validate the selfies, and then validate smiles like (a) above.
  3) For the valid samples, figure out how the loss changes as we move from invalid to valid samples. (decile metrics)
  4) Find out the Cohen's D group statistic between the valid and invalid samples.

V. "Break" SELFIES
  1) This step is trying to come up with a reduced representation of the SELFIES (SMILES?), because variations from canonical SMILEs are likely to be found in the market, and the frequency here tells us something about this?

VI. Outcome Distribution

VII. Generalization

VIII. Prior
```