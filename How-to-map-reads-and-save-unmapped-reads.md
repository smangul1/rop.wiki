Given the bam file with both mapped and unmapped reads use the following command to extract the unmapped reads:

```
samtools view -f 0x4 -bh  all.bam | samtools bam2fq - >$unmapped.fastq
```