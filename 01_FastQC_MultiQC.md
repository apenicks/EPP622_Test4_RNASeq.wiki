***1.) Set up a working directory

```
cd /lustre/isaac24/proj/UTK0505/apenicks/module4_test_rnaseq
mkdir -p 01_multiqc
cd 01_multiqc
```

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


| Sample Name | Dups | GC | Seqs |
| -- | -- | -- | -- |
| 56.5% | 46.0% | 26.0M |
| 67.9% | 46.0% | 26.0M |
| 51.9% | 46.0% | 26.4M |
| 68.7% | 46.0% | 26.4M |
| 51.6% | 46.0% | 24.9M |
| 67.8% | 46.0% | 24.9M |
| 55.6% | 46.0% | 26.9M |
| 67.5% | 46.0% | 26.9M |
| 52.7% | 46.0% | 28.5M |
| 69.1% | 46.0% | 28.5M |
| 52.5% | 46.0% | 25.1M |
|67.6% | 46.0% | 25.1M |


