# SMILES Bond Remover - Molecular Tail Finder

## Overview
This project takes any SMILES string and removes one bond at a time to show all possible fragments. It helps to understand which part (Tail) of a molecule can be removed and how it affects the molecule.

## What This Code Does?
1. Takes a SMILES input from user (Example: Aspirin)
2. Finds all bonds in the molecule
3. Removes bonds one by one (Single Bond Remover)
4. Shows the Cut SMILES - the new fragments after cutting
5. Calculates Molecular Weight (MW) of each fragment

## Why This Project is Useful?
In Drug Design, scientists often cut the Tail of a molecule to:
- Reduce Molecular Weight
- Improve Drug Properties
- Make the drug fit better into the protein

This tool shows all possible cuts in one go, so work becomes easy .

## Example Output
Input SMILES: `CC(=O)OC1=CC=CC=C1C(=O)O`
Output:
- Fragment 1: `C` - MW: 15.04
- Fragment 2: `O-C0c1ccccc1C(=O)O` - MW: 165.12

This means if we remove the `C` tail, MW reduces by 15.04.

## Tools Used
- Python
- RDKit - For SMILES handling and MW calculation

## How to Run?
1. Install RDKit: `pip install rdkit`
2. Run the notebook
3. Enter any SMILES and see all cuts

## Author
Imam Mohaideen
