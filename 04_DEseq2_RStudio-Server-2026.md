RStudio was needed to run DESeq2, which normalizes those counts for sequencing depth and performs statistical tests to identify which genes changed significantly between 0h and 3h. It also provides an interactive workspace to generate figures (like heatmaps and count plots) and export clean gene lists for ShinyGO.

**1.) Open RStudio through UTK Open OnDemand**

`https://login2.isaac.utk.edu/pun/sys/dashboard/`

Select Interactive Apps → RStudio Server 2026.

**Configure the session parameters:**

Account: ISAAC-UTK0505

Partition: short

QOS: short

Hours: 3

Cores: 4

**Working directory:** `/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/05_deseq2`

***2.) Launch***

File → New File → R Script

```
# Load pre-installed class packages
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))
library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)

# Verify and set working directory
setwd("/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/05_deseq2")
getwd()

# Locate featureCounts output tables
count_files <- list.files("../04_FeatureCounts", pattern = "\\.counts\\.txt$",
                          full.names = TRUE)
count_files

# Extract sample names and construct integer count matrix
sample_names <- gsub("\\.counts\\.txt$", "", basename(count_files))

count_list <- lapply(count_files, function(f) {
  tab <- read.table(f, header = TRUE, sep = "\t", row.names = 1,
                    comment.char = "#", check.names = FALSE)
  tab[[ncol(tab)]]
})

count_matrix <- as.data.frame(count_list)
colnames(count_matrix) <- sample_names

gene_ids <- rownames(read.table(count_files[1], header = TRUE, sep = "\t",
                                row.names = 1, comment.char = "#",
                                check.names = FALSE))
rownames(count_matrix) <- gene_ids
count_matrix[] <- lapply(count_matrix, as.integer)

# Construct sample metadata table (0h reference vs. 3h treatment)
samples <- data.frame(
  sample_id = sample_names,
  time      = sub("^Col_(0h|3h)_rep[0-9]+$", "\\1", sample_names),
  replicate = sub("^Col_(0h|3h)_rep([0-9]+)$", "\\2", sample_names)
)
samples$time      <- factor(samples$time, levels = c("0h", "3h"))
samples$replicate <- factor(samples$replicate)
stopifnot(all(samples$sample_id == colnames(count_matrix)))

# Build DESeqDataSet and run differential expression testing
dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData   = samples,
  design    = ~ time
)
dds <- DESeq(dds)

# Plot dispersion estimates
plotDispEsts(dds)

# Extract and save full results table
res <- results(dds)
summary(res)

res_ord <- res[order(res$padj, -abs(res$log2FoldChange)), ]
write.csv(res_ord, file = "star_featurecounts_results.csv")

# Variance stabilizing transformation and PCA plot
vsd <- vst(dds)
plotPCA(vsd, intgroup = c("time"))

# MA plots (3h vs. 0h and 0h vs. 3h contrasts)
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))
plotMA(res_time, ylim = c(-12, 12))

res_time_rev <- results(dds, alpha = 0.05, contrast = c("time", "0h", "3h"))
plotMA(res_time_rev, ylim = c(-12, 12))

# Filter and export significant DEGs (padj < 0.05)
res_sig <- as.data.frame(res[which(res$padj < 0.05), ])
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)), ]
write.csv(res_sig, file = "star_featurecounts_sig_results.csv")

# Volcano plot
EnhancedVolcano(res, x = "log2FoldChange",
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = "padj")

# Normalized count plot for target cold-response gene (AT4G25480)
plotCounts(dds, gene = "gene-AT4G25480", intgroup = "time")

# create a heatmap using the vst object from above (top 20 genes based on log2foldChange)
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 20)]
mat <- assay(vsd)[top_genes, ]
mat <- mat - rowMeans(mat)
mat <- data.frame(mat)

# Export formatted Arabidopsis AGI locus IDs (padj < 0.05 & |log2FC| > 1) for ShinyGO
up_genes   <- sub("^gene-", "", rownames(subset(res_sig, log2FoldChange > 1)))
down_genes <- sub("^gene-", "", rownames(subset(res_sig, log2FoldChange < -1)))

writeLines(up_genes, "shinygo_upregulated_3h.txt")
writeLines(down_genes, "shinygo_downregulated_3h.txt") 
```

Plots pane, use the navigation arrows `(← / →)` to review each generated plot and click Export → Save as Image (or Save as PDF) to save local copies.

**Heatmap**
<img width="1001" height="624" alt="image" src="https://github.com/user-attachments/assets/75b3a00d-0888-40b5-9d8b-22ff2a8f42f4" />
This heatmap shows the top 20 genes with the biggest expression changes between 0h and 3h. The sample tree at the top cleanly groups the three 3h samples on the left and the three 0h samples on the right, showing consistent results across replicates. Most of these top genes shift from low expression (blue) at 0h to high expression (red/orange) at 3h, led by key _Arabidopsis_ stress-response genes (CBF1, CBF2, and DREB1A/CBF3).   



**Single-Gene Normalized Count Plot**
<img width="1134" height="729" alt="image" src="https://github.com/user-attachments/assets/e22aaaaa-d249-4fea-83a7-2fe808160193" />
This plot shows the normalized expression levels of a single gene, gene-AT4G25480 (DREB1A/CBF3), across the 0h and 3h sample groups. At 0h, all three biological replicates have very low read counts (roughly 10 to 45 normalized counts), whereas at 3h, expression jumps dramatically and tightly clusters above 15,000 normalized counts on a logarithmic scale. This confirms that AT4G25480 is strongly and consistently turned on after 3 hours.   


**Volcano Plot**
<img width="1001" height="624" alt="image" src="https://github.com/user-attachments/assets/3d3392de-65dd-402e-8c08-6457dfb11578" />
This volcano plot shows how 33,245 plant genes respond after 3 hours of cold exposure compared to normal room temperature. Each dot represents a single gene: dots further to the right increased in activity during cold stress, dots further to the left decreased, and dots higher up represent results we can be most statistically confident in. The dense spray of red dots rising sharply on the right highlights the top "standout" genes, showing that when exposed to cold, the plant rapidly turns on a large wave of protective genes rather than shutting genes down.


**MA Plot**
<img width="1001" height="624" alt="image" src="https://github.com/user-attachments/assets/515562d9-da8c-4807-8c22-27b9f0041896" />
This MA plot compares how active each gene is overall against how much its activity changed between normal room temperature and 3 hours of cold stress. Each dot represents a single plant gene: dots further to the right are genes that are naturally more active, while dots further above or below the middle line changed the most. The blue dots highlight genes with statistically reliable shifts—showing that already-active genes need only a small change to stand out, whereas low-activity genes on the left need a massive jump to rise above background noise (with the blue cloud below the line representing genes strongly turned up during cold exposure).   

**Disperson Plot**
<img width="1001" height="624" alt="image" src="https://github.com/user-attachments/assets/896eb6a9-e09a-4b65-a93e-87e43676c3a0" />
This dispersion plot shows how `DESeq2` models biological variability (dispersion) across gene expression levels (mean normalized counts) to prevent false positives in differential expression testing. Each black dot represents a single plant gene's raw variance estimate across biological replicates—lowly expressed genes on the left exhibit higher, noisier variance, whereas highly expressed genes on the right remain far more consistent. The red curve tracks the fitted mean-dispersion trend across the transcriptome, and the blue dots represent the final empirical Bayes "shrunken" estimates used in statistical testing, which pull noisy raw estimates toward the trend line while preserving genuinely high-variance outliers (blue-circled dots above the curve) so they are not misclassified as significant hits.   


