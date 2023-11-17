```
I. Preprocessing

1) Take the 4 "prior" (i.e. from mass spectrometry datasets) datasets and create clean+augmented training/testing smiles (with vocabulary files for training).
2) May not be important going forward = Take the GDB13 1M "sample" file and create clean+augmented training smiles (with vocabulary).
3) Take the 2 training datasets (ChEMBL/GDB13) and create clean+augmented training smiles (with vocabulary).
  a) May not be important going forward = Fingerprint similarity is used to get sufficient training samples.

Both SMILES and SELFIES "representations" are generated in each case.

II. Training (RNN+Transformer)

  1) Train the model using the passed-in parameters, and save the `model.pt`/sampled smiles/loss/timing info. Samples 500K samples to feed to step III.

III. (For making figures) Evaluate Trained Models

  1) Calculate metrics on generated smiles/selfies:
    a) Distribution distance metrics between the input smiles/selfies and the generated ones.
    b) Chemical/Structural descriptors of generated smiles/selfies.

IV. Sample more (~100M in total) molecules from trained models (these samples could be used in step III).

  1) Generate CSV file(s) from pre-trained models. (~10M smiles) (sample-molecules)
  2) Find out which ones of these are valid/invalid:
    a) For SMILES, use the `RDKit` module to try to create molecules out of the smiles.
    b) For SELFIES, use the `selfies` module (with possible constraints) to validate the selfies, and then validate smiles like (a) above.
  3) May not be important = For the valid samples, figure out how the loss changes as we move from invalid to valid samples. (decile metrics)
  4) May not be important = Find out the Cohen's D group statistic between the valid and invalid samples.
  5) Generate samples in parallel and then merge them. (tabulate-molecules)
  6) outer/inner-write-uniq (on Slack) missing from repo.

  output = 100M samples, with count of each unique molecule.

V. One-time experiment = May not be important = "Break" SELFIES
  1-20% of generated smiles are not valid.
  What if we removed the validity constraints from `selfies` and tried to see if we get better coverage?
  1) This step is trying to come up with a reduced representation of the SELFIES (SMILES?), because variations from canonical SMILEs are likely to be found in the market, and the frequency here tells us something about this?

VI. Outcome Distribution (doesn't feed into subsequent steps, but useful for manual review).

VII. Generalization (one time experiment)

VIII. Prior (important!)
  - For an unknown molecule with a given mass, find out which of the generated molecules with that mass (with some margin of error), is most frequent in our sampled dataset. Our sampling is likely to follow the real-life distribution.
  - *-formula-prior.R scripts evaluate the samples from the point of view of the atoms (just the formula)
  - *-structural-prior.R scripts evaluate it from a 2D representation point of view.
  These two scripts write out a csv file for the structural/formula matches against entries in PubChem. The resulting csv.gz is used for human evaluation.
```