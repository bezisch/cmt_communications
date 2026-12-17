# CMT Doublespeak Analysis

Code and data for the analysis of oil majors' internal and external communications on carbon mitigation technologies (CCUS, hydrogen, and biofuels).

## Requirements

- Python 3 with `pandas`, `numpy`, `matplotlib`, and `openpyxl`
- LaTeX with `pdflatex` (only needed to rebuild `input_data_statements.pdf`)

## Main input files

- `combined_manual_clara_reviewed_19.11.xlsx` — reviewed statement coding (main input)
- `combined_manual_clara_04.09_missing_years.xlsx` — manual year backfill
- `clara_doc_type_classifications_14.09.xlsx` — document audience classifications
- `archive/` — earlier and raw source files

## Usage

Run `Figures_Tables_Doublespeak_CMT.ipynb` from this folder or from anywhere inside `CSSN_Projects`; the notebook locates the project root automatically. Execute the cells in order.

## Main outputs

Figures:

- `ccus.pdf` / `ccus.png`
- `hydrogen.pdf` / `hydrogen.png`
- `biofuels.pdf` / `biofuels.png`

Tables and data:

- `statement_counts_by_audience.xlsx` / `.tex` — confident, skeptical, and overall statement counts
- `company_breakdown.xlsx` / `.tex` — counts by company
- `doc_type_distribution.tex` — document types by audience
- `search_terms_by_cmt.tex` — search terms per technology
- `input_data_statements.tex` / `.csv` / `.pdf` — full coded statement table
- `combined_manual_clara_cleaned_16.12.csv` — cleaned reviewed workbook

## Note on figure filenames

The manuscript refers to `fig:*_symbol_matrix_with_noyear`, but the notebook currently writes `ccus.pdf`, `hydrogen.pdf`, and `biofuels.pdf`. Either update the manuscript figure paths or change the save names in the notebook.
