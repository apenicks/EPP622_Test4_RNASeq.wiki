**1.)** Follow `https://bioinformatics.sdstate.edu/go/`

**2.)** Set Species to Arabidopsis thaliana and keep FDR cutoff at 0.05

**3.)** Copy all AGI locus IDs from `shinygo_upregulated_3h.txt`, paste them into the input box, and click Submit.

**4.)** Copy all AGI locus IDs from `shinygo_downregulated_3h.txt`, paste them into the input box, and click Submit.

**5.)** Download the GO Biological Process enrichment chart and KEGG pathway enrichment table via the Download buttons.

| Direction (3h vs. 0h) | Top Enriched KEGG Pathways | nGenes / Pathway Genes | Fold Enrichment | Enrichment FDR | Biological Interpretation |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Up-Regulated** ($\log_2\text{FC} > 1$) | Carotenoid biosynthesis | 6 / 32 | 5.1 | 1.6E-02 | Abscisic acid (ABA) stress hormone precursor synthesis |
| **Up-Regulated** ($\log_2\text{FC} > 1$) | Circadian rhythm - plant | 7 / 43 | 4.5 | 1.6E-02 | Timepoint shift and circadian gating of cold/stress regulators |
| **Up-Regulated** ($\log_2\text{FC} > 1$) | Plant-pathogen interaction | 23 / 216 | 2.9 | 3.3E-04 | Rapid calcium and defense signaling activation |
| **Up-Regulated** ($\log_2\text{FC} > 1$) | MAPK signaling pathway - plant | 13 / 146 | 2.4 | 3.8E-02 | Early kinase stress-response cascade |
| **Up-Regulated** ($\log_2\text{FC} > 1$) | Plant hormone signal transduction | 34 / 433 | 2.1 | 9.5E-04 | Downstream stress-hormone signaling |
| **Down-Regulated** ($\log_2\text{FC} < -1$) | Sulfur cycle | 6 / 21 | 20.6 | 1.9E-05 | Suppression of primary sulfur assimilation |
| **Down-Regulated** ($\log_2\text{FC} < -1$) | Flavonoid biosynthesis | 6 / 25 | 17.3 | 2.4E-05 | Downregulation of phenylpropanoid secondary metabolites |
| **Down-Regulated** ($\log_2\text{FC} < -1$) | Sulfur metabolism | 7 / 40 | 12.6 | 2.4E-05 | Reduced sulfur-containing compound synthesis |
| **Down-Regulated** ($\log_2\text{FC} < -1$) | Glucosinolate biosynthesis | 4 / 26 | 11.1 | 5.2E-03 | Suppression of sulfur-rich defense metabolites |
| **Down-Regulated** ($\log_2\text{FC} < -1$) | Biosynthesis of secondary metabolites | 37 / 1339 | 2.0 | 9.1E-04 | Broad shift away from specialized metabolite production |

This table compares the top biological pathways significantly turned up or down in Arabidopsis thaliana after 3 hours. Stress-response, defense, and hormone-signaling pathways—including carotenoid biosynthesis, plant-pathogen interaction, and MAPK signaling—were upregulated, while secondary metabolite pathways like sulfur metabolism, glucosinolate biosynthesis, and flavonoid biosynthesis were downregulated. Together, these shifts highlight a clear resource trade-off as the plant pauses specialized metabolite production to prioritize rapid stress signaling.