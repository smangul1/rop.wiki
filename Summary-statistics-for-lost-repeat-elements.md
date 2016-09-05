Starting with release 1.0.5, summary statistics for lost repeat elements is provided. Thanks for contribution from Kevin Wesel at [Bruins-In-Genomics (B.I.G.) Summer Program](http://qcb.ucla.edu/big-summer/). Currently available as a standalone application. We are planning to ingrate this functionality in the ROP in the next release. 

Here we explain how to use a script that turns the lost repeats results of ROP into two files, one human-readable `.tsv` file and one graphing-ready `.csv` output file that both summarize the data into numeric tables.

###Very Brief Summary:

The program takes two parameters, an ROP output file and the directory where new output files should be saved, and returns in those output files the frequency of reads per element in a vertical TSV file and a horizontal CSV file.

###Part 1: Important Things to Know Before Using the Script

The SLR script requires a repBase file in the same directory location as the script itself. This file should include all elements that the reads are matched up to.

For example:

```
HERVH-ERV1-Eutheria
X21_LINE-CR1-Mammalia
UCON50-hAT-Mammalia
Charlie22a-hAT-Mammalia
PrimLTR79-ERV1-Homo sapiens
LTR89-ERV3-Mammalia
TIGGER5-Mariner/Tc1-Homo sapiens
LTR25-int-ERV1-Primates
HERV18-Endogenous Retrovirus-Homo sapiens
UCON55-SINE2/tRNA-Mammalia
MER21I-ERV1-Homo sapiens
LTR1F2-ERV1-Primates
Tigger3c-Mariner/Tc1-Primates
LTR13-ERV2-Homo sapiens
X9a_DNA-DNA transposon-Mammalia
EUTREP16-EUTREP16-Eutheria
UCON96-Repetitive element-Mammalia
LTR14B-ERV2-Homo sapiens
ALR2-SAT-Homo sapiens
```

Both output files will return the number of reads that matched to each element, even in that number is 0. See more details below for more information about the organization of the output files.

###Part 2: Parameters the Script Takes

The script takes two parameters.

First, it takes in a `.tsv` file of ROP output data. The absolute path of the data should be provided after the python script is called. The file of output results should look like this:

