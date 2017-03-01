Given the bam file with both mapped and unmapped reads use the following command to extract the unmapped reads:

```
samtools view -f 0x4 -bh  all.bam | samtools bam2fq - >unmapped.fastq
```

In case you need to extct each read from a pair to a separate file please use the follwoing commands:

```
samtools view -uf64 TCGA-CZ-4862.bam |samtools bam2fq - | gzip >x_1.fq.gz
samtools view -uf128 TCGA-CZ-4862.bam |samtools bam2fq - |gzip >x_2.fq.gz
```