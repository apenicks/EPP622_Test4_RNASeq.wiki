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
