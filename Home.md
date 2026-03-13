[PROPTIMUS LIVE](https://proptimus.ceitec.cz/live) is a freely available application for the local constrained α-carbons optimisation of protein structures. It is powered by the [GFN-Force-Field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239), accelerated by a divide-and-conquer [RAPHAN](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full) approach. 
This website is free and open to all users, with no login requirement.


# Input protein structure

The main page allows uploading the protein structure and setting the pH at which the optimised structure is to be protonated (in case the protein contains no hydrogens). The PROPTIMUS LIVE application supports three input options: The first option is to upload a PDB file. The second option is to enter a four-character PDB ID, and the protein is then downloaded from [PDB](https://www.rcsb.org/). The third option is to enter the UniProt accession number, and the protein is downloaded from [AlphaFold DB](https://alphafold.ebi.ac.uk/). The PDB IDs can be obtained from the PDB, whereas the UniProt codes for the proteins can be obtained from AlphaFold DB. 

The page also includes two examples of input from the AlphaFold DB.
<img width="928" height="276" alt="image" src="https://github.com/user-attachments/assets/e9aa61a5-5e0a-4bd9-bef6-860b0c154d0a" />

# Preprocessing
If hydrogen atoms are missing in the protein, the structure
undergoes preprocessing, which comprises two distinct phases:

1) **Correction of unphysically positioned atoms:** In
the case of ML-predicted structures from AlphaFold DB,
non-physically positioned atoms are detected, removed, and
subsequently re-added. Atoms
in unphysical positions are identified based on the discrepancy
between the set of canonical bonds as defined in Chemical
Compound Dictionary ([CCD](https://www.wwpdb.org/data/ccd)) and those inferred by [RDKit](https://www.rdkit.org/docs/GettingStartedInPython.html).
Removal and re-addition are performed using the [Biopython](https://biopython.org/wiki/Documentation)
and [PDB2PQR](https://pdb2pqr.readthedocs.io/en/latest/) libraries.

2) **Adding hydrogens:** Hydrogen atoms are added to the
structure based on the user-defined pH. For proteins consisting
of standard amino acids, the [PDB2PQR](https://pdb2pqr.readthedocs.io/en/latest/) software is employed
alongside the PROPKA3 library (33), which considers the
influence of the surrounding environment when determining the
protonation states of titratable residues. If the protein includes
non-standard residues, PROPTIMUS LIVE utilises a more
universal hydride library (34); however, this library determines
the protonation states of titratable amino acids solely based on
their dissociation constants.


# Optimisation status page

This page informs a user about the optimisation job status (queued or running) and about the maximum estimated remaining time. If the user wants to close the page, it is necessary to save the address of the Optimisation status page for later access to the optimisation results. 

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/fdb00940-e157-4a9c-ac2c-13d3e9a4ed61" />
</p>


When the optimisation is complete, the user is redirected to the Optimisation results page. 

## Optimisation process
If the user enters a UniProt ID, the structure is downloaded from the AlphaFold DB in PDB format. The downloaded or user-uploaded structure is then checked for the presence of non-physically predicted atoms. Any structural errors found are resolved by removing the incorrectly predicted atoms and re-adding them using the pdb2pqr tool. If the structure contains any non-standard residues, the check for non-physically placed atoms is skipped. Then the structure is protonated by the pdb2pqr tool [Olsson2011] at the user-defined pH. Pdb2pqr tool is run with default settings. If the user uploads a protein structure with hydrogen atoms, the addition of hydrogens by the pdb2pqr tool is skipped. Subsequently, protein optimisation is performed using a physics-based, generic, partially polarizable force field, GFN-Force-Field [Spicher2020], implemented in the xtb software [Bannwarth2021]. Solvent is included during optimisation via the ALPB model [Ehlert2021]. The calculation is accelerated by a divide-and-conquer RAPHAN approach, whose results are comparable to those obtained by optimisation with constrained α-carbons. The average optimisation speed is usually 1000 atoms per minute. Details regarding the RAPHAN approach are described in a separate [article](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full).

# Optimisation results page

This page includes optimisation process identifiers, visualisation of original and optimised structures and a download data section.

## Visualization of the structures
PROPTIMUS LIVE integrates the Mol* viewer [Sehnal2021] to display both the original and optimised structures. 

<p align="center">
<img width="500"  alt="image" src="https://github.com/user-attachments/assets/af6cf69d-b3bc-45d4-875e-cd33869fe0e8" />
</p>

## Results download

The ”Download optimised structure” button allows the user to download a ZIP file containing two files, specifically:

* **PDB** file contains coordinates of the original structure. 
* **PDB** file contains coordinates of the optimised structure by PROPTIMUS LIVE.



# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Ondrej Schindler ([ondrej.schindler@mail.muni.cz](mailto:ondrej.schindler@mail.muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/proptimus_live/issues).
Thank you!

