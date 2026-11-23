***1.)Activate the rnaseq environment and install the subread package (which provides featureCounts)-***
```
conda activate rnaseq
conda install subread
```

***2.) Set up a working directory***
```
mkdir -p 04_FeatureCounts
cd 04_FeatureCounts
```

***3.)Utilize the text below in the vim text editor for the slurm script-***
```
vi FeatureCounts.sh
```

***4.)Utilize the text below in the vim text editor for the slurm script-***
```
#!/bin/bash
#SBATCH --job-name=ftrCnts
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Quantify paired-end reads per gene across all sorted BAM files
for BAM in /lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/03_star/*.Aligned.sortedByCoord.out.bam
do
    # Extract clean sample prefix (e.g., Col_0h_rep1)
    SAMPLE="${BAM##*/}"
    SAMPLE="${SAMPLE%.Aligned.sortedByCoord.out.bam}"

    echo "$BAM $SAMPLE"

    featureCounts \
    -p \
    -s 2 \
    -T 8 \
    -t gene \
    -g ID \
    -F GTF \
    -a /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
    -o ${SAMPLE}.counts.txt \
    $BAM
done
```

***4.)Run the slurm script-***
```
sbatch featureCounts.qsh
squeue --me
```

***5.) Multiqc***
```
multiqc .
```

***6.) The html was secure copied to my Downloads directory on a seperate window onmy personal laptop.  ***
```
scp apenicks@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/04_FeatureCounts/multiqc_report.html ~/Downloads/featurecounts_multiqc_report.html
```

***File pathway:***
multiqc_data directory: /lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/04_FeatureCounts/multiqc_data

html:
/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/04_FeatureCounts/multiqc_report.html

**Gene Quantification (`featureCounts`)**
In this step, `featureCounts` (from the `subread` package) converts the STAR-aligned BAM files into raw gene-level expression counts for each sample. Using a Slurm batch script, the tool compares the coordinate-sorted paired-end alignments against the *Arabidopsis thaliana* reference genome annotation (`genomic_modified.gff`) in strand-specific mode (`-s 2`), tallying how many read fragments map to each annotated gene ID and outputting individual count tables (`.counts.txt`) and MultiQC summary logs for downstream DESeq2 analysis.

***General Statistics***
<img width="1111" height="227" alt="image" src="https://github.com/user-attachments/assets/c6308d33-76fe-4885-ab04-932794ea6184" />

***featureCounts***
<img width="1086" height="309" alt="image" src="https://github.com/user-attachments/assets/e244d391-f216-4ff2-94e2-c63b2c01599e" />


These MultiQC charts summarize the **featureCounts read quantification** across all six *Arabidopsis thaliana* samples (`Col_0h` and `Col_3h`, three replicates each), showing that **96.2%–96.5% of aligned reads** were cleanly assigned to annotated genes. In the stacked bar chart, roughly **48M–55M individual mates/reads per library** fall into the **Assigned** category (blue), while the remaining ~3.5%–3.8% are discarded due to **Unassigned: Multi Mapping** (red), **Unassigned: No Features** (dark gray, intergenic/intronic), or **Unassigned: Ambiguity** (orange, overlapping genes). These exceptionally high and consistent assignment rates across all replicates confirm clean mRNA library preparation with negligible genomic DNA contamination, providing reliable gene-level counts for `DESeq2`.
