***1.) Set up a working directory***

```
cd /lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq
mkdir -p 01_multiqc
cd 01_multiqc
```

Create a slurm script
```
vi multiqc.sh
```

Utilize the text below in the vim text editor for the slurm script-
```
#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Make output dir if it doesn't already exist
mkdir -p fastqc_output_test4

# Run fastqc on all files
fastqc --outdir ./fastqc_output_test4 -t 4 /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*.fastq.gz

# Summarize with multiqc
multiqc ./fastqc_output_test4
```

To run the slurm script-
`sbatch rmultiqc.sh`

The progress was evaluated by `squeue --me`.

The output file pathway: `/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/02_multiqc_data`

The html pathway: `/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/02_multiqc_data`

The html was secure copied to my Downloads directory on a seperate window onmy personal laptop.
`scp apenicks@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq/02_multiqc_data/multiqc_report.html ~/Downloads/`

***General Statistics***
| Sample Name | Dups | GC | Seqs |
| -- | -- | -- | -- |
| Col_0h_rep1_1 | 56.5% | 46.0% | 26.0M |
| Col_0h_rep1_2 | 67.9% | 46.0% | 26.0M |
| Col_0h_rep2_1 | 51.9% | 46.0% | 26.4M |
| Col_0h_rep2_2 | 68.7% | 46.0% | 26.4M |
| Col_0h_rep3_1 | 51.6% | 46.0% | 24.9M |
| Col_0h_rep3_2 | 67.8% | 46.0% | 24.9M |
| Col_3h_rep1_1 | 55.6% | 46.0% | 26.9M |
| Col_3h_rep1_2 | 67.5% | 46.0% | 26.9M |
| Col_3h_rep2_1 | 52.7% | 46.0% | 28.5M |
| Col_3h_rep2_2 | 69.1% | 46.0% | 28.5M |
| Col_3h_rep3_1 | 52.5% | 46.0% | 25.1M |
| Col_3h_rep3_2 |67.6% | 46.0% | 25.1M |

***Sequence Counts***
<img width="1096" height="432" alt="image" src="https://github.com/user-attachments/assets/4c0fa3a0-426a-49c0-b757-49301e7cf763" />


***Explanation***
The MultiQC report confirms high quality and consistency across all 12 paired-end FASTQ files (_1 and _2 reads for the six 0h and 3h replicates). All samples show uniform sequencing depth (24.9M to 28.5M read pairs per library with identical forward and reverse counts) and a consistent 46.0% GC content, ruling out sample contamination or truncated files. While sequence duplication rates appear elevated (~52–69%), this is normal for RNA-seq libraries due to abundant transcripts rather than poor sequencing quality.   


