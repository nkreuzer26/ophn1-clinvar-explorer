# OPHN1 variants in ClinVar: an exploratory summary

**Interactive viewer:** https://YOUR-USERNAME.github.io/ophn1-clinvar-explorer/

## Purpose

This project is a small exploratory summary of the variants listed in ClinVar for *OPHN1*, the gene behind OPHN1-related X-linked intellectual disability. A Jupyter notebook loads a ClinVar download, cleans it, counts variants by clinical classification and variant type, and maps them along the OPHN1 protein. It also builds a one-page interactive viewer. The main observation is that nearly half of the OPHN1 variants in ClinVar are of uncertain significance (VUS) or have conflicting classifications, and that most of these are missense variants. The work is descriptive. It does not reclassify any variant and it is not for clinical interpretation.

All code was written by Nate Kreuzer-Batioja with assistance from the Claude AI model Opus 5.2. 
## Data sources

| Source | Details |
| --- | --- |
| ClinVar | Search for "OPHN1" on the [ClinVar website](https://www.ncbi.nlm.nih.gov/clinvar/?term=OPHN1), downloaded in tabular format on **December 14, 2026**. File: `data/clinvar_download_20261214_215433.tsv` (739 records). |
| UniProt | Entry [O60890 (OPHN1_HUMAN)](https://www.uniprot.org/uniprotkb/O60890/entry), entry version 193 (November 4, 2026), checked on December 14, 2026. Protein length: 802 amino acids. Domain features: PH, residues 265 to 368, and Rho-GAP, residues 380 to 564. |
| Pfam (via InterPro) | BAR domain, residues 6 to 247, from the Pfam family [PF16746](https://www.ebi.ac.uk/interpro/entry/pfam/PF16746/) as matched to O60890. Checked on December 14, 2026, through the InterPro API and manually on the [InterPro protein page for O60890](https://www.ebi.ac.uk/interpro/protein/UniProt/O60890/). UniProt links to this family but gives no coordinates for it, so the BAR boundaries come from Pfam. |
| Transcript | MANE Select transcript NM_002547.3 (protein NP_002538.1, Ensembl ENST00000355520.6), as listed in the UniProt entry. ClinVar names OPHN1 variants on this transcript, and all protein positions here come from it. |

## How to run it

Tested with Python 3.13, using pandas 2.2 and 3.0 and matplotlib 3.9 and 3.11.

```bash
git clone https://github.com/YOUR-USERNAME/ophn1-clinvar-explorer.git
cd ophn1-clinvar-explorer
pip install -r requirements.txt
jupyter notebook ophn1_clinvar_summary.ipynb
```

In Jupyter, choose **Run > Run All Cells** (or **Kernel > Restart & Run All**). The notebook runs in a few seconds and writes:

- `figures/` : the three PNG figures below
- `data/ophn1_variants_clean.csv` : the cleaned variant table
- `index.html` : the interactive viewer

To use a newer ClinVar download, put the new file in `data/` and change `CLINVAR_FILE` and `DOWNLOAD_DATE` in the first code cell.

## Files

| File | What it is |
| --- | --- |
| `ophn1_clinvar_summary.ipynb` | The analysis notebook |
| `viewer_template.html` | Layout and JavaScript for the viewer. The notebook inserts the data into it. |
| `index.html` | The finished viewer, built by the notebook. Open it in a browser, or host it with GitHub Pages. |
| `data/` | The ClinVar download and the cleaned table |
| `figures/` | Figures saved by the notebook |
| `requirements.txt` | Python packages needed |

## Main results

Of 739 records in the download, 143 are large deletions, duplications or rearrangements that span more than one gene. These were set aside. The remaining 596 variants affect OPHN1 alone.

| Classification group | Variants | Percent |
| --- | --- | --- |
| Pathogenic / Likely pathogenic | 106 | 17.8 |
| VUS (uncertain significance) | 255 | 42.8 |
| VUS: conflicting classifications | 26 | 4.4 |
| Benign / Likely benign | 209 | 35.1 |

### Figure 1. Variants by classification

![Variants by classification](figures/fig1_classification_counts.png)

### Figure 2. Variant type split by classification

Of 261 missense variants, 229 (88%) are VUS or conflicting. Pathogenic and likely pathogenic variants are mostly nonsense, frameshift, splice-site, or exon-level deletions or duplications (93 of 106).

![Variant type by classification](figures/fig2_variant_type_by_classification.png)

### Figure 3. Protein map (main figure)

398 variants have a protein position and are plotted along the protein. The other 198 (intronic, splice-site, UTR, and exon-level deletions or duplications) have no protein position and are not on the map. The three domains (BAR, PH, Rho-GAP) cover 66% of the protein. 45 of the 59 mapped pathogenic or likely pathogenic variants fall inside a domain (14 in BAR, 12 in PH, 19 in Rho-GAP). VUS are found along the whole protein: 134 of 241 mapped VUS or conflicting variants are inside a domain, and 99 are in the C-terminal region after the Rho-GAP domain. The BAR domain is drawn in a lighter gray because its boundaries come from Pfam, not UniProt.

![Protein map](figures/fig3_protein_map.png)

### Interactive viewer

![Interactive viewer with a search for R243W](figures/viewer_screenshot.png)

`index.html` shows the same map in a browser. You can hover over or click a variant for details and a ClinVar link, search by protein change (`p.Arg243Trp` or `R243W`) or cDNA change (`c.727C>T`), and filter by classification and variant type. Variants without a protein position are listed in a separate panel. To publish it, turn on GitHub Pages for the repository (Settings > Pages > deploy from the main branch, root folder).

## How the data was handled

These are the choices made during cleaning. Each one is also explained in the notebook.

- **File format.** Each data row in the ClinVar download ends with an extra tab. The notebook reads the file with `index_col=False` so the columns line up with the header.
- **OPHN1 only.** A variant is kept when the `Gene(s)` column is exactly `OPHN1`. Anything that lists more genes is set aside.
- **Classification.** The germline classification is used. "Conflicting classifications of pathogenicity" is counted as a sub-group of VUS and shown separately. The download does not say which classifications are in conflict.
- **Protein change.** The `Protein change` column is empty for synonymous variants and some indels, so the protein change is read from the variant name instead, for example `(p.Arg243Trp)`. For a range such as `p.Val39_Asp42del`, the first residue is used as the position.
- **Variant type.** Taken from ClinVar's `Molecular consequence` column. When two consequences are listed, the more severe one is kept. Three records had no consequence and their type was worked out from the name. These are flagged in the `type_inferred` column of the cleaned table. Two of them are old records on transcript version NM_002547.2 with no protein change in ClinVar. Their deletion lengths (13 and 14 bases) are not multiples of three, so they are counted as frameshifts, and they are not on the protein map.
- **Small deletion/duplication.** This group holds the 22 deletions or duplications inside OPHN1 that ClinVar describes by genomic coordinates only, usually one or more exons. Few-base deletions and duplications are counted by their effect (frameshift, in-frame indel, splice, or intronic).

## Limitations

- This is descriptive and exploratory. No statistical test was done, and no variant is reclassified.
- It is not for clinical interpretation. For any variant, go to the ClinVar record and the submitting laboratories.
- ClinVar entries can include duplicates and submitter disagreements. One row is one ClinVar variation record. The same family can be behind more than one submission, and the same change can be recorded in more than one way.
- Counts represent who gets tested and which laboratories submit to ClinVar. They do not show how common a variant is.
- Domain boundaries come from two sources. PH and Rho-GAP are UniProt Domain features. The UniProt entry lists the BAR domain only through cross-references, without coordinates, so its boundaries (6 to 247) are the Pfam PF16746 match. Pfam boundaries come from a sequence model and are approximate. Pfam's own boundaries for PH (267 to 363) and Rho-GAP (389 to 536) are a little narrower than UniProt's.
- The ClinVar tabular download has no submission-level detail. It does not show how many submitters reported a variant or what evidence they used.
- ClinVar changes over time. These numbers describe the download of December 14, 2026.
- Protein positions follow ClinVar's names on NM_002547.3. Predicted protein changes for splice-site variants are not available, so those variants are not placed on the protein.

## Acknowledgements

Variant data from [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) (NCBI). Protein annotation from [UniProt](https://www.uniprot.org/) and [Pfam/InterPro](https://www.ebi.ac.uk/interpro/). Figures use the Okabe-Ito colorblind-safe palette.
