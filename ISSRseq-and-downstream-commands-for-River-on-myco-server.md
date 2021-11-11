
## Reads are in /data/rpasquale/reads

```bash
cd /data/rpasquale/reads
cd .. ## to go up one level
cd reads ## to go back into reads dir
```

## Get rid of the '_001' at the end of fastq files, then get rid of '_L001' in the middle

```bash
cd reads ## to go back into reads dir
rename 's/_001.fastq.gz/.fastq.gz/' *
rename 's/_L001//' *
```

## Create a samples list, save in directory above 'reads'

```bash
ls *_R1.fastq.gz > ../samples.txt
```

## Removes the '_R1.fastq.gz' from the ends of the names in the samples list

```bash
sed 's/._R1.fastq.gz//g' samples.txt > samples2.txt
```

It helps to check that there is no trailing return after the last sample name! You can open in a text editor, check, delete final return, and save


## Run step 1: read trimming and pseudoreference assebbly

```bash
nohup ISSRseq_AssembleReference.sh -O test_river_issr -I reads -S samples2.txt -R WV13_S12 -N A_nidus_plastome_NC_045119.fasta -T 30 -M 55 -H 0 -P primers.fasta -K 51 -L 150 -X 18 &

## for reference
 -O [desired prefix of output directory]
 -I [path to directory containing sequences]
 -S [path to the samples file
 -R [verbatim name of sample to be used for to create the reference assembly]
 -T [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]
 -M [minimum post-trim read length]
 -H [number of bases to hard trim from the end of reads]
 -P [fasta file of ISSR motifs used. Must end in .fa or .fasta]
 -K [kmer choice for ABYSS assembly]
 -L [minimum assembled contig length]
 -N [negative reference in fasta format to filter reads against, ex. sequenced plastome or specific contaminant]
 -X [bbduk trimming kmer, equal to or longer than shortest primer used]
```

## to check the pseudoreference assembly stats:

```bash
bbstats /test_river_issr_2021_11_11_10_57/final_reference_assembly.fa

## Output:

```bash
Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                 18,488          18,488       4,538,864       4,538,864   100.00%
    100                 18,488          18,488       4,538,864       4,538,864   100.00%
    250                  5,578           5,578       2,174,251       2,174,251   100.00%
    500                    947             947         639,520         639,520   100.00%
   1 KB                     53              53          62,985          62,985   100.00%
```


## Run step 2: create bam files, sort them, and remove duplicate reads

Use the directory name created by 'AssembleReference' for -O

```bash
nohup ISSRseq_CreateBAMs.sh -O test_river_issr_2021_11_11_10_57 -T 30 &

-O [desired prefix of output directory]
-T [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]
```

## Run step 3: Use GATK HaplotypeCaller best practices to call SNPs and create a filtered .vcf file 

```bash
nohup ISSRseq_AnalyzeBAMs.sh -O test_river_issr_2021_11_11_10_57 -T 30 -P 2 &

-O [desired prefix of output directory]
-T [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]
-P [ploidy of organism]
```

## Step 4: "Thin" the vcf file to 1 SNP per locus. This avoids analyzing linked SNPs and is required for e.g. STRUCTURE, PCA, etc.


```bash
vcftools --vcf filtered_SNPs.vcf --out thinned_filtered_SNPs.vcf --thin 1800 --recode

## Here, we set '--thin' to 1800 bp, which is longer than the longest contig in the pseudoreference (Lmax = 1634)
```






