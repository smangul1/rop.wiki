#  ROP : Read Origin Protocol 

![ROP](https://github.com/smangul1/rop/blob/master/docs/rop.png)
## Quick Start 
ROP discovers the source of unmapped reads, which originated from complex RNA molecules, recombinant B and T cell receptors and microbial communities.
 
Download ROP using 
```
github clone https://github.com/smangul1/rop.git
```
Install ROP from the base directory

```
cd rop
./install.sh
```

Download reference database 
```
python getDB.py ~/
```

Run ROP analysis by a single command

```
python rop.py example/unmappedExample.fastq example/ropOut/
```

Find ROP analysis in `example/ropOut/` directory. Learn more about ROP output  [here](https://github.com/smangul1/rop/wiki/ROP-output-details) 

Use the sidebar on the right to navigate ROP tutorial. 

# What is ROP

ROP is a computational protocol aimed to discover the source of all unmapped, which originate from complex RNA molecules, recombinant B and T cell receptors and microbial communities. We have tested ROP on 1 trillion reads from 10641 RNA-Seq samples across at least 54 tissues and 2630 individuals.  The ROP accounts for 99.9% of all reads, compared to 82.9% by conventional mapping-based protocols. ROP is able to profile: 
- repeats
- hyper-edited RNAs
- circRNAs, gene fusions, trans-splicing events
- recombined B and T cell receptor repertoires
- microbial communities. 

The 'dumpster diving' profile of unmapped reads output by our method is not limited to RNA-Seq technology and may be applied to whole-exome and whole-genome sequencing.





In general case, you need to map the reads with any of available high-throughput aligners (e.g. STAR, tophat2) and save unmapped reads in .bam (binary format, requires less space) or .fastq (text format). The instructions how to map the reads and save the unmapped reads are provided in the ROP tutorial. The benchmarking of RNA aligners is provided in the recent Nature Methods study : Baruzzo, Giacomo, et al. "Simulation-based comprehensive benchmarking of RNA-seq aligners." Nature methods 14.2 (2017): 135-139.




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