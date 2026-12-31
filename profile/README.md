# Pedicord Lab

We study how commensal microbes influence intestinal and systemic physiology and immune responses,
at the University of Cambridge — Department of Medicine and the Cambridge Institute of Therapeutic
Immunology & Infectious Disease (CITIID). The work combines functional metagenomics, in vivo models,
cellular immunology, transcriptomics and proteomics.

This organisation holds the software we release. Each tool is documented in its own repository;
reference data too large for GitHub is deposited at Zenodo and cited by DOI.

## Tools

### [MycoMAPS](https://github.com/Pedicord-Lab-Org/MycoMAPS) — gut fungi from shotgun metagenomes

Fungi are a small part of the gut metagenome, so most reads that look fungal are not. MycoMAPS maps
every read to a curated, contamination-screened catalogue of 622 gut-associated species and reports
a species only when its reads are spread evenly over the genome and match it as closely as reads of
that species should. A call whose reads match too loosely is reported at genus level rather than
under a wrong name.

### [preMAPS](https://github.com/Pedicord-Lab-Org/preMAPS) — what to check before you assemble

Pre-assembly QC, host removal and sample-provenance screening in one Snakemake workflow. It never
writes human host reads to disk, screens a curated mitogenome panel for species mislabelling and
foreign eukaryotes, and counts host sex chromosomes during host removal.

### [MGBC-Toolkit](https://github.com/Pedicord-Lab-Org/MGBC-Toolkit) — translating between mouse and human guts

Finds the closest taxonomically and functionally related species between the human and mouse gut
microbiotas, and locates functions of interest across the two hosts. Built on the Mouse
Gastrointestinal Bacteria Catalogue (Beresford-Jones et al., *Cell Host & Microbe*, 2021).

## How we release things

Each repository carries its own installation instructions, a `CHANGELOG.md` and a `CITATION.cff`.
Reference databases are deposited at Zenodo rather than committed, and the repository README gives
the DOI to download. Database versions are numbered independently of software versions, so a
release states which database it was built and tested against, and a published analysis can pin the
exact version it used.

Issues and pull requests are welcome on the relevant repository.

## Contact

[pedicordlab.com](https://pedicordlab.com)
