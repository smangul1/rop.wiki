#  Read Origin Protocol 

## Quick Start 
Read Origin Protocol (ROP) discovers the source of unmapped reads, which originated from complex RNA molecules, recombinant B and T cell receptors and microbial communities.
 
How to download the latest version of ROP

```
github clone https://github.com/smangul1/rop.git
```

How to install ROP from the base directory

```
./install.sh
```
How to run ROP:

```
python rop.py example/unmappedExample.fastq example/ropOut/
```

Find ROP analysis in `example/ropOut/` directory. The structure of ROP output is described [here](https://github.com/smangul1/rop/wiki/ROP-output-details) 




This tutorial focuses on performing a comprehensive analysis of unmapped reads to profile repeats, circRNAs, gene fusions, trans-splicing events, recombined B/T-cell receptor sequences and microbial communities. This tutorial is a step-by-step description of the ROP (Read Origin Protocol) to explore the unmapped reads left from your study.

We assume you have a basic knowledge of sequence analysis and of Unix-based operating systems (although you should be able to run the pipeline on MacOS, some commands may require modification). If you have limited knowledge of UNIX, we encourage you to follow the [Unix Tutorial](https://github.com/smangul1/rop/wiki/UNIX-Tutorial). 

* [What is ROP?](https://github.com/smangul1/rop/wiki/What-is-ROP%3F)
* [How ROP works?](https://github.com/smangul1/rop/wiki/How-ROP-works%3F)
* [How to install ROP?](https://github.com/smangul1/rop/wiki/How-to-install-ROP%3F)
* [Unix Tutorial](https://github.com/smangul1/rop/wiki/UNIX-Tutorial)
* [Get started](https://github.com/smangul1/rop/wiki/Get-started)
* [ROP analysis: one RNA-Seq sample](https://github.com/smangul1/rop/wiki/ROP-analysis:--one-RNA-Seq-sample)
* [How to run ROP for mouse](https://github.com/smangul1/rop/wiki/How-to-run-ROP-for-mouse)
* [ROP analysis via qsub](https://github.com/smangul1/rop/wiki/ROP-analysis-via-qsub)
* [ROP analysis of multiple samples via qsub array](https://github.com/smangul1/rop/wiki/ROP-analysis-of-multiple-samples-via-qsub-array)
* [Immune profiling by ROP (ImReP)](https://github.com/smangul1/rop/wiki/Immune-profiling-by-ROP-(ImReP))
* [ImRep across multiple samples](https://github.com/smangul1/rop/wiki/ImRep-across-multiple-samples)
* [ROP input details](https://github.com/smangul1/rop/wiki/ROP-input-details)
* [ROP output details](https://github.com/smangul1/rop/wiki/ROP-output-details)
* [How to map reads and save unmapped reads?](https://github.com/smangul1/rop/wiki/How-to-map-reads-and-save-unmapped-reads)
* [Source of every last read](https://github.com/smangul1/rop/wiki/Source-of-every-last-read)
* [Additional options](https://github.com/smangul1/rop/wiki/Additional-options)
* [Additional options (gprofile)](https://github.com/smangul1/rop/wiki/Additional-options-(gprofile))
* [**NEW!!!** Assigning multi mapped reads into genomic categories (gprofile)](https://github.com/smangul1/rop/wiki/Assigning-multi-mapped-reads-into-genomic-categories-(gprofile))
* [How to calculate immune diversity?](https://github.com/smangul1/rop/wiki/How-to-calculate-immune-diversity%3F)
* [How to run hyper editing pipeline?](https://github.com/smangul1/rop/wiki/How-to-run-hyper-editing-pipeline)
* [Summary statistics for lost repeat elements](https://github.com/smangul1/rop/wiki/Summary-statistics-for-lost-repeat-elements)

The following wiki articles refer to the features which are no longer supported:

* [ROP output details (IgBLAST)](https://github.com/smangul1/rop/wiki/ROP-output-details-(IgBLAST))

The following wiki articles are prepared to help those, who are planning to extend or improve ROP tool.  
 
* [How to prepare the ROP reference database for a new organism](https://github.com/smangul1/rop/wiki/How-to-prepare-the-ROP-reference-database-for-a-new-organism)
* [How to prepare gene annotations for gprofile](https://github.com/smangul1/rop/wiki/How-to-prepare-gene-annotations-for-gprofile)




Please do not hesitate to contact us (smangul@ucla.edu) if you have any comments, suggestions, or clarification requests regarding the tutorial or if you would like to contribute to this resource.