# Overview

[PROPTIMUS LIVE](https://proptimus.ceitec.cz/) is a freely available application for the constrained α-carbons optimisation of (but not limited to) ML-predicted protein structures. 
It is powered by the [GFN-Force-Field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239), accelerated by a divide-and-conquer [RAPHAN](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full) approach. 
This website is free and open to all users, with no login requirement.


# Main Page

The main page allows uploading the chosen structure from AlphaFold DB and setting the pH at which the optimised structure is to be protonated. The structure must be defined by its UniProt [UniProt2019] accession number (so-called UniProt ID or UniProt code). The user also has the option to upload their own structure in PDB format:

<p align="center">
<img width="500"  alt="image" src="https://github.com/user-attachments/assets/7b1d598c-1545-44cd-99f1-15583c5723a9" />
</p>

The UniProt codes of the proteins can be obtained directly from AlphaFold DB. Here, you can search for your protein, gene, or organism. Examples of UniProt codes accepted by PROPTIMUS LIVE: [A0A159JYF7](https://alphafold.ebi.ac.uk/entry/AF-A0A159JYF7-F1), or [Q5VSL9-4](https://alphafold.ebi.ac.uk/entry/AF-Q5VSL9-4-F1). 

By clicking on the “Start optimisation” button, the optimisations start, and the user is redirected to the Calculation progress page.

# Optimisation status page

This page informs a user about the optimisation job status (queued or running) and about the maximum estimated remaining time. If the user wants to close the page, it is necessary to save the address of the Optimisation status page for later access to the optimisation results. 

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/fdb00940-e157-4a9c-ac2c-13d3e9a4ed61" />
</p>


When the optimisation is complete, the user is redirected to the Optimisation results page. 

## Optimisation details
If the user enters a UniProt ID, the structure is downloaded from the AlphaFold DB in PDB format. The downloaded or user-uploaded structure is then checked for the presence of non-physically predicted atoms. Any structural errors found are resolved by removing the incorrectly predicted atoms and re-adding them using the pdb2pqr tool. If the structure contains any non-standard residues, the check for non-physically placed atoms is skipped. Then the structure is protonated by the pdb2pqr tool [Olsson2011] at the user-defined pH. Pdb2pqr tool is run with default settings. If the user uploads a protein structure with hydrogen atoms, the addition of hydrogens by the pdb2pqr tool is skipped. Subsequently, protein optimisation is performed using a physics-based, generic, partially polarizable force field, GFN-Force-Field [Spicher2020], implemented in the xtb software [Bannwarth2021]. Solvent is included during optimisation via the ALPB model [Ehlert2021]. The calculation is accelerated by a divide-and-conquer RAPHAN approach, whose results are comparable to those obtained by optimisation with constrained α-carbons. The average optimisation speed is usually 1000 atoms per minute. Details regarding the RAPHAN approach are described in a separate [article](https://www.biorxiv.org/content/10.1101/2025.11.24.690085v1.full).

# Optimisation results page

This page includes optimisation process identifiers, visualisation of original and optimised structures and a download data section.

## Visualization of the structures
**PROPTIMUS LIVE** integrates the Mol* viewer [Sehnal2021] to display both the original and optimised structures. 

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

# References
* [Jumper2021] Jumper, J., Evans, R., Pritzel, A., Green, T., Figurnov, M., Ronneberger, O., ..., Hassabis, D. (2021). Highly accurate protein structure prediction with AlphaFold. **Nature**, 596(7873), 583-589.
* [Varadi2022] Varadi, M., Anyango, S., Deshpande, M., Nair, S., Natassia, C., Yordanova, G., ..., Velankar, S. (2022). AlphaFold Protein Structure Database: massively expanding the structural coverage of protein-sequence space with high-accuracy models. **Nucleic acids research**, 50(D1), D439-D444.
* [UniProt2019] UniProt Consortium. (2019). UniProt: a worldwide hub of protein knowledge. **Nucleic acids research**, 47(D1), D506-D515.
* [Olsson2011] Olsson, M. H., Søndergaard, C. R., Rostkowski, M., Jensen, J. H. (2011). PROPKA3: consistent treatment of internal and surface residues in empirical pKa predictions. **Journal of chemical theory and computation**, 7(2), 525-537.
* [Sehnal2021] Sehnal, D., Bittrich, S., Deshpande, M., Svobodová, R., Berka, K., Bazgier, V., ... & Rose, A. S. (2021). Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures. **Nucleic Acids Research**, 49(W1), W431-W437.
* [Spicher2020] Spicher, S., & Grimme, S. (2020). Robust atomistic modeling of materials, organometallic, and biochemical systems. **Angewandte Chemie International Edition**, 59(36), 15665-15673.
* [Bannwarth2021] Bannwarth, C., Caldeweyher, E., Ehlert, S., Hansen, A., Pracht, P., Seibert, J., ... & Grimme, S. (2021). Extended tight‐binding quantum chemistry methods. **Wiley Interdisciplinary Reviews: Computational Molecular Science**, 11(2), e1493.
* [Ehlert2021] Ehlert, S., Stahn, M., Spicher, S., & Grimme, S. (2021). Robust and efficient implicit solvation model for fast semiempirical methods. **Journal of Chemical Theory and Computation**, 17(7), 4250-4261.
* [Schindler2023] Schindler, O., Berka, K., Cantara, A., Křenek, A., Tichý, D., Raček, T., & Svobodová, R. (2023). αCharges: partial atomic charges for AlphaFold structures in high quality. **Nucleic Acids Research**, gkad349.

