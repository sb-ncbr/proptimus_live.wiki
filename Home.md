[PROPTIMUS LIVE](https://proptimus.ceitec.cz/live) is a freely available application for the local constrained α-carbons optimisation of protein structures. It is powered by the [GFN-Force-Field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239), accelerated by a divide-and-conquer [RAPHAN](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full) approach. 
This website is free and open to all users, with no login requirement.


# Input protein structure

The main page allows uploading the protein structure and setting the pH at which the optimised structure is to be protonated (in case the protein contains no hydrogens). The PROPTIMUS LIVE application supports three input options: The first option is to upload a PDB file. The second option is to enter a four-character PDB ID, and the protein is then downloaded from [PDB](https://www.rcsb.org/). The third option is to enter the UniProt accession number, and the protein is downloaded from [AlphaFold DB](https://alphafold.ebi.ac.uk/) (v6).  In the AlphaFold DB, multiple structure predictions may be available for a single UniProt entry. In such cases, the UniProt ID and the prediction number can be input (e.g., Q09FC8-3). The PDB IDs can be obtained directly from the PDB, whereas the UniProt codes can be obtained from AlphaFold DB. 

The page also includes two examples of input from the AlphaFold DB via UniProt of proteins.

<img width="400"  alt="image" src="https://github.com/user-attachments/assets/e9aa61a5-5e0a-4bd9-bef6-860b0c154d0a" />

Please note that if a PDB file contains multiple models, only the first model is used as input.


# Optimisation status page

When a protein is submitted, the user is redirected to the optimisation status page, which displays the optimisation job status (queued or running) and the estimated maximum remaining time. If the user wants to close the page, they must save the Optimisation status page address for later access to the optimisation results. 

<p align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/fdb00940-e157-4a9c-ac2c-13d3e9a4ed61" />
</p>

When the optimisation is complete, the user is redirected to the Optimisation results page. 


# Protein structure optimisation 
## Preprocessing
If hydrogen atoms are missing in the protein, the structure
undergoes preprocessing, which comprises two distinct phases:

1) **Correction of unphysically positioned atoms:** In
the case of ML-predicted structures from AlphaFold DB,
non-physically positioned atoms are detected, removed, and
subsequently re-added. Atoms in unphysical positions are identified based on the discrepancy
between the set of canonical bonds as defined in Chemical
Compound Dictionary ([CCD](https://www.wwpdb.org/data/ccd)) and those inferred by [RDKit](https://www.rdkit.org/docs/GettingStartedInPython.html).
Removal and re-addition are performed using the [Biopython](https://biopython.org/wiki/Documentation)
and [PDB2PQR](https://pdb2pqr.readthedocs.io/en/latest/) libraries. 

Example of non-physically positioned atoms in TYR22 and MET26 in [Q9RS06](https://alphafold.ebi.ac.uk/entry/Q9RS06):
<img width="400" alt="image" src="https://github.com/user-attachments/assets/ebd7f8e7-9553-4042-b345-6892161e4e6b" />
</div>

Please note that this process is applicable only to non-physically positioned atoms in the side chains of residues. 



2) **Adding hydrogens:** Hydrogen atoms are added to the
structure based on the user-defined pH. For proteins consisting
of standard amino acids, the [PDB2PQR](https://pdb2pqr.readthedocs.io/en/latest/) software is employed
alongside the [PROPKA3](https://propka.readthedocs.io/en/latest/) library, which considers the
influence of the surrounding environment when determining the
protonation states of titratable residues. If the protein includes
non-standard residues, PROPTIMUS LIVE utilises a more
universal [hydride](https://hydride.biotite-python.org/) library; however, this library determines the protonation states of titratable amino acids solely based on their dissociation constants.


## Optimisation 
Protein optimisation is performed using a physics-based, generic, partially polarizable force field, GFN-Force-Field, implemented in the [xtb](https://xtb-docs.readthedocs.io/en/latest/xcontrol.html). Solvent is included during optimisation via the ALPB model. The calculation is accelerated by a divide-and-conquer RAPHAN approach, whose results are comparable to those obtained from constrained-α-carbon optimisation. The average optimisation speed is usually 1000 atoms per minute for proteins without ligands. If a
When a protein contains non-standard residues, the calculation takes approximately twice as long because no atoms are constrained within these residues. 

Details regarding the RAPHAN approach are described in a separate [article](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full).

Please note that GFN-FF is fully generic, so the input protein structure must be reasonably close
to a “normal” chemical-bonding situation such that the GFN-FF initial topology analysis works properly.

# Optimisation results 

After optimisation finishes, the user is redirected to the page with the optimisation results. PROPTIMUS LIVE integrates the [Mol* Viewer](https://molstar.org/) to display one of four available scenes:
1) Original structure & Optimised structure
2) Prepared structure & Optimised structure  (this scene is available only if the structure was preprocessed)
3) Trajectory & Optimised structure
4) Optimised structure

In these scenes, atoms of optimised structure are coloured by element, whereas the original and prepared structures, together with the trajectory, are coloured transparently grey. An optimised structure can also be coloured on a white-to-blue scale to highlight atoms that have significantly changed their positions during optimisation.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0051edb1-9cfb-47f3-ace0-78f879625c84" />
<img width="400"  alt="image" src="https://github.com/user-attachments/assets/9c985e7a-4d12-474e-8acd-ae85cc5162ac" />

Three tables with calculation logs are accessible to the user
via the Results page. The first table contains information on
residues that contained non-physically positioned atoms, along
with whether these atoms were successfully repaired during
preprocessing. The second table lists residues that failed to
converge during optimisation (see Limitations). The third table
lists inter-residue interactions that were formed or broken during
the optimisation process. Users can zoom in on respective
residues in the Mol* Viewer through links in the table.


The ”Download optimised structure” button allows the user to download a ZIP file containing four PDB files, specifically:

* **original.pdb** file contains coordinates of the original structure. 
* **prepared.pdb** file contains coordinates of the prepared structure. This PDB file is included only if structures was preprocessed.
* **trajectory.pdb** file contains coordinates of the trajectory of the optimisation. 
* **optimised.pdb** file contains coordinates of the optimised structure by PROPTIMUS LIVE.









# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Ondrej Schindler ([ondrej.schindler@mail.muni.cz](mailto:ondrej.schindler@mail.muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/proptimus_live/issues).
Thank you!

