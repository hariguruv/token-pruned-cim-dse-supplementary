# Supplementary material: model-based design-space exploration of token-pruned Transformer attention across SRAM, RRAM and digital in-memory computing

Supplementary material of the paper

> M. V and R. Sakthivel, "Model-Based Design-Space Exploration of Token-Pruned
> Transformer Attention Across SRAM, RRAM, and Digital In-Memory Computing,"
> *IEEE Access*, submitted, 2026.

DOI of this record: assigned by Zenodo when release v1.0 is published (see the Zenodo badge / release page)
Code, data and appendices: https://github.com/hariguruv/token-pruned-cim-dse
GitHub: https://github.com/hariguruv/token-pruned-cim-dse-supplementary

## Contents

```
Supplementary_Figures.pdf      Figs. S1–S7 with captions (cited in the paper)
Supplementary_Figures.tex      LaTeX source of the PDF
tables/
  INDEX.csv                    file -> paper table, caption, number of rows
  Table5_ ... Table14_*.csv    result tables of the reported run, one CSV per paper table
figures/
  paper/                       the figure files used in the paper (PDF, PNG)
  supplementary/               Figs. S1–S7
  source/                      SVG, 600-dpi PNG and 600-dpi TIFF versions of every figure
  unused_in_paper/             two figures produced by the run that the paper does not show
```

## Where the numbers come from

The CSV files are transcribed from the result tables of the manuscript. As
the paper states, numbers given to three decimals or fewer were read from the
plotted points of the result figures, so they are accurate to about one unit
in the last digit. Table 14 (final comparison on all tasks) is still
incomplete in the manuscript (entries "–").

The raw output files of the Colab run are named in the manuscript but are not
in this record: `summary.json`, `component_ablation.csv`,
`dse_hypervolume_summary.csv`, `final_results.csv`, and the tables of
evaluated designs, robustness, buffer study and calibration. Add them to a
folder `run_outputs/` before publishing the record, so the exact values are
archived next to the transcribed ones.

## Licence

CC BY 4.0.

## How to cite

M. V and R. Sakthivel, "Supplementary material for model-based design-space
exploration of token-pruned Transformer attention across SRAM, RRAM and
digital in-memory computing," Zenodo, v1.0, 2026, doi: (Zenodo DOI of release v1.0).
