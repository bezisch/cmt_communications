# CMT communications analysis

Code and data for the analysis of oil majors' internal and external communications on carbon mitigation technologies (CCUS, hydrogen, and biofuels).

## Requirements

- Python 3 with `pandas`, `numpy`, `matplotlib`, and `openpyxl`
- LaTeX with `pdflatex` (only needed to rebuild `input_data_statements.pdf`)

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

