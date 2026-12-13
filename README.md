# REBIRTIN Peptide Library

Sequences, computed structures and properties, and published evidence for 128 cosmetic and research peptides.

- **Version:** 3.71 (data checked 2026-12-13)
- **Dataset DOI:** [10.5281/zenodo.25151680](https://doi.org/10.5281/zenodo.25151680)
- **Data descriptor:** [10.5281/zenodo.25153935](https://doi.org/10.5281/zenodo.25153935)
- **Online library, methods, editorial policy and change log:** https://www.rebirtin.com/research
- **Publisher:** Guangdong Yaozhuang Medical Skincare Research Institute (药妆（广东）医学护肤品研发院), Guangzhou, China
- **Curator:** Qi Quan ([ORCID 0009-0002-8254-5823](https://orcid.org/0009-0002-8254-5823))
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Files

| File | Contents |
|---|---|
| `rebirtin-peptide-library.csv` | One row per peptide (128): INCI and other names, sequence and modifications, formula, molar and monoisotopic mass, CAS RN, PubChem CID, InChIKey, SMILES, parent protein, regulatory listings (China IECIC, EU CosIng), evidence counts and reference numbers. |
| `rebirtin-studies.csv` | Study details for 216 published studies: design, subjects or model, sample size, control, duration, dose, endpoint, result as reported, statistics, and whether the study is industry-linked. |
| `rebirtin-references.csv` | The 242 references cited, with PubMed and DOI links. |
| `rebirtin-references.bib` / `.ris` | The same references for reference managers. |
| `rebirtin-peptide-structures.sdf` | One computed 3D conformer per peptide with a structure of its own (RDKit ETKDGv3 + MMFF94), identifiers as SD fields. Computed models, not experimental structures. |
| `rebirtin-pubchem-substances.sdf` | The 125 substances in PubChem deposition format (ASCII), as submitted to PubChem. |

Text files are UTF-8 (CSV with byte-order mark, comma-separated). The data files are synchronised from https://www.rebirtin.com by the workflow in `.github/workflows/sync.yml`.

## Identifiers

Each peptide has a stable page at `https://www.rebirtin.com/<id>`, for example
[`palmitoyl-pentapeptide-4`](https://www.rebirtin.com/palmitoyl-pentapeptide-4).
A Bioregistry prefix `rebirtin` has been requested
([biopragmatics/bioregistry#2273](https://github.com/biopragmatics/bioregistry/issues/2273)).

## Methods in brief

- Properties are computed from each structure with RDKit; identifiers are matched to PubChem and CAS registries.
- Statements about effects rest only on articles in peer-reviewed journals; each study's details were read from its PubMed abstract and, where open, its full text.
- Every cited article indexed in PubMed is checked for retractions, expressions of concern and published corrections; the check is repeated monthly.
- Effects are described as observed in the published studies; nothing in this dataset is a claim about any product.

## Interests

REBIRTIN offers several of these peptides as ingredients and in products. The library describes ingredients only.

## How to cite

Qi Q. *The REBIRTIN Peptide Library: an open, versioned dataset of structures, computed properties and curated published evidence for 128 cosmetic and research peptides.* Zenodo; 2026. https://doi.org/10.5281/zenodo.25153935

Dataset: Qi Q. *REBIRTIN Peptide Library* (version 3.71). Zenodo; 2026. https://doi.org/10.5281/zenodo.25151680

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Citations and abstracts of the referenced articles remain with their publishers; this dataset links to them.
