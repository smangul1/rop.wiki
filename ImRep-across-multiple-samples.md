This is relevant to release ROP v1.0.6. We are planning to incorporate this is the next ROP release

Prior to moving all assembled CDR3s into one place, we need to rename full_cdr3.txt to incorporate the sample name.

```
while read line; do mv ${line}/antibodyProfile/full_cdr3.txt SRR2109479.sra/antibodyProfile/full_cdr3_${line}.txt;done<samples.txt
```