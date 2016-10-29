Given the bam file with both mapped and unmapped reads use the following command to extract the unmapped reads:

```
samtools view -f 0x4 GTEX-N7MS-0009.bam | awk 'BEGIN{OFS=""}{print "@",$1,"\n",$10,"\n+\n",$11;}' >GTEX-N7MS-0009_unmapped.fastq
```