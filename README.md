# AMP-biofilm-analysis
![Dataset DOI reserved: 10.5281/zenodo.25298694](https://img.shields.io/badge/Dataset_DOI_reserved-10.5281%2Fzenodo.25298694-blue) ![Python 3](https://img.shields.io/badge/Python-3-blue) [![Code license: MIT](https://img.shields.io/badge/Code_license-MIT-green)](LICENSE)

Workflow for quantifying biofilm responses to antimicrobials under flow
Which Treatments Keep Biofilms from Growing Back? A Platform for Comparing Antimicrobial Peptides
Nona Hashemi, Thuanny Borba Rios, Jianna Evans, Mahboobeh Nasiri, Octávio Luiz Franco and Samuel M. D. Oliveira

Does removing more cells from a biofilm mean fewer bacteria will grow back? In this study, the treatments that detached the most cells differed from those that caused the most membrane damage. Measuring recovery overnight revealed differences that neither immediate measurement captured on its own.

The study used a microfluidic platform to compare antimicrobial peptides, an antibiotic and their combinations against established Escherichia coli and Staphylococcus aureus biofilms under controlled flow. The combination experiments paired the antibiotic with EcDBS1R5 for E. coli and CrotAMP14 for S. aureus.
What the study found
- In S. aureus, the antibiotic alone reduced relative surface retention by 96.4%. After overnight recovery, 82.9% of cells had intact membranes, close to 83.5% in the untreated control. The corresponding fraction was 6.0% after the low-antibiotic, high-peptide combination.
- In E. coli, three combinations produced liquid optical density readings near background, yet colonies were detectable on plates. Liquid measurements alone would have missed evidence of recovery.
- In both species, the low-dose combination scored higher than the high-dose combination across the three imaging measurements.
Guide to the figures
Question	Main figures	Supplementary figures
How does the platform connect microscopy with single-cell analysis?	1–2	S1–S5
How many cells remained attached relative to the medium control?	3	S2
What fraction of the remaining cells had intact membranes?	4	S3, S6–S7
What did microscopy, liquid optical density (OD₆₀₀) and colony growth show after overnight recovery?	5	S8–S11
How did treatment scores compare within and across species?	6–7	S12

| Question | Main figures | Supplementary figures |
| --- | --- | --- |
| How does the platform connect microscopy with single-cell analysis? | 1–2 | S1–S5 |
| How many cells remained attached relative to the medium control? | 3 | S2 |
| What fraction of the remaining cells had intact membranes? | 4 | S3, S6–S7 |
| What did microscopy, liquid optical density (OD₆₀₀) and colony growth show after overnight recovery? | 5 | S8–S11 |
| How did treatment scores compare within and across species? | 6–7 | S12 |

Supplementary Figure S13 and Tables 1–5 document replication, image metadata, cell classification, reference counts, exploratory comparisons and sample linkage.
Interpreting the scores
The composite score gives equal weight to reductions in attached-cell count, the membrane-intact fraction immediately after treatment and the membrane-intact fraction after overnight recovery. Each measurement is relative to the medium control for that species. Higher scores indicate larger overall reductions. Figure 6 plots 100 − score as surface height, so higher scores appear lower on the surface.

Liquid OD₆₀₀ and plate measurements provide additional evidence of recovery and do not enter the score. The membrane-intact fraction alone cannot establish how many cells grew back.
Missing measurements. For three E. coli combinations (D–D, HA–LP and LA–HP), the overnight membrane-intact fraction could not be determined. The analysis assigned zero when calculating and plotting the scores. These scores are upper bounds. The corresponding S. aureus minus E. coli differences are lower bounds. A missing measurement does not establish absence of regrowth.

The rankings are descriptive. Supplementary Figure S13 distinguishes biological samples from imaging fields, technical wells and plate views.
