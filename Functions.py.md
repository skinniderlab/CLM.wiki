### clean_mol(smiles, representation='SMILES', stereochem=False): 
Construct a molecules from a SMILES string, removing stereochemistry and explicit hydrogen, and setting aromaticity. 
``` 
Paramenters:
     1. all_smiles
     2. stereochem:  If False, stereochemistry information will be removed from the molecule.
     3. selfies: If True, it indicates that the input is in SELFIES format, not SMILES.
     4. deepsmiles: If True, it indicates that the input is in DeepSMILES format, not SMILES.
```
```
Functionalities: 
     1.  
```

### remove_salts_solvents(mol, hac=3)
Remove solvents and ions that have max 'hac' heavy atoms

### NeutraliseCharges(mol, reactions=None)
