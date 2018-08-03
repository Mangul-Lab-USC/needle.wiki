![](https://github.com/smangul1/needle/blob/master/Needle.logo.png)

# Quick Start
Needle (full name: Needle in a haystack) combines alignment and assembly for comprehensive virome, mycobiome, and  eukaryome profiling on the strain level. Needle first identifies candidate microbial reads and assemble those into contigs. Mapping contigs onto the reference allow one to identify individual specific strains and corresponding structural variants.  

Download needle

```
git clone https://github.com/smangul1/needle.git
```

Install needle and download necessary references

```
cd needle
./install.sh
```

Run needle by a single command
- for BAM file

```
./needle.sh toy.example.bam toy.example
```
- or FASTQ file
```
./needle.sh -fastq toy.example.fastq toy.example
```

Find needle analysis in `toy.example` directory. Learn more about Needle output [here](https://github.com/smangul1/needle/wiki/Needle-output-details)


