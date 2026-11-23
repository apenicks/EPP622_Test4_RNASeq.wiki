###Read Alignment (STAR) and Gene Quantification (featureCounts)

***1.) Set up a working directory***

```
mkdir -p 03_star
cd 03_star
```

***2.)Generate a slurm script-***
```
vi star_index.sh
```

Utilize the text below in the vim text editor for the slurm script-
```
#!/bin/bash
#SBATCH --job-name=star_index
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=apenicks@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

mkdir -p Star_index

STAR \
--runMode genomeGenerate \
--genomeDir ./Star_index \
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/GCA_000001735.2_TAIR10.1_genomic.fna \
--runThreadN 8 \
--genomeSAindexNbases 12 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbGTFtagExonParentGene gene \
--sjdbGTFtagExonParentGeneName locus_tag \
--sjdbOverhang 149
```

***3.)To run the slurm script-***
```
sbatch star_index.sh
squeue --me
```


###Align Paired-End Reads with STAR


*** 4.) Create and open the alignment Slurm script inside 03_star***
```
vi star_map.sh
```

Utilize the text below in the vim text editor for the slurm script-
```
#!/bin/bash
#SBATCH --job-name=star
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@utk.edu
#SBATCH --mem=64G

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run STAR on each paired-end sample
for R1 in /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*_1.fastq.gz
do
    R2="${R1/_1.fastq/_2.fastq}"
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_1.fastq.gz}"

    echo "$R1 $R2 $SAMPLE"

    STAR \
     --genomeDir ./Star_index \
     --readFilesIn $R1 $R2 \
     --readFilesCommand zcat \
     --outFileNamePrefix ${SAMPLE}. \
     --outSAMtype BAM SortedByCoordinate \
     --runThreadN 8 \
     --outTmpDir ./tmp_${SAMPLE}
done
```

***5.)To run the slurm script-***
```
sbatch star_map.sh
squeue --me
```

***5.)Run MultiQC-***
```
multiqc .
```
