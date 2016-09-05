Starting with release 1.0.5, summary statistics for lost repeat elements is provided. Thanks for contribution from Kevin Wesel at [Bruins-In-Genomics (B.I.G.) Summer Program](http://qcb.ucla.edu/big-summer/). Currently available as a standalone application. We are planning to ingrate this functionality in the ROP in the next release. 

Here we explain how to use a script that turns the lost repeats results of ROP into two files, one human-readable `.tsv` file and one graphing-ready `.csv` output file that both summarize the data into numeric tables.

###Very Brief Summary:

The program takes two parameters, an ROP output file and the directory where new output files should be saved, and returns in those output files the frequency of reads per element in a vertical TSV file and a horizontal CSV file.

###Part 1: Important Things to Know Before Using the Script

The SLR script requires a repBase file in the same directory location as the script itself. This file should include all elements that the reads are matched up to.

For example: