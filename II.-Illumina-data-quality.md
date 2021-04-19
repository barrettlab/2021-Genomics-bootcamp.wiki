# 1. Illumina short-read data 

Illumina data are in a format called **FASTQ**

[Illumina's explanation of FASTQ format](https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html)<br>

The file extension is typically '.fastq' or 'fq'.  General FASTQ format:
```bash
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65
```
A more realistic example:
```bash
@HWI-EAS209_0006_FC706VJ:5:58:5894:21141#ATCACG/1
TTAATTGGTAAATAAATCTCCTAATAGCTTAGATNTTACCTTNNNNNNNNNNTAGTTTCTTGAGATTTGTTGGGGGAGACATTTTTGTGATTGCCTTGAT
+HWI-EAS209_0006_FC706VJ:5:58:5894:21141#ATCACG/1
efcfffffcfeefffcffffffddf`feed]`]_Ba_^__[YBBBBBBBBBBRTT\]][]dddd`ddd^dddadd^BBBBBBBBBBBBBBBBBBBBBBBB
```
[From Wikipedia](https://en.wikipedia.org/wiki/FASTQ_format):<br>
    Line 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line).<br>
    Line 2 is the raw sequence letters.<br>
    Line 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.<br>
    Line 4 encodes the quality values for the sequence in Line 2, and must contain the same number of symbols as letters in the sequence.<br>
**Notice the 6-letter barcode, unique to each sequencing library, in the @ and + headers**

# 2. Downloading FASTQ data from the Sequence Read Archive using SRAtools
[SRA](https://www.ncbi.nlm.nih.gov/sra)
```bash
fastq-dump -X 2 SRR001666 --split-3
### Read 2 spots for SRR001666
### Written 2 spots for SRR001666
```
From the Wikipedia page:<br>
```bash
head SRR001666_1.fastq  SRR001666_2.fastq
###  Because SRA stores the read names as their own format, you can specify the original format:
fastq-dump -X 2 SRR001666 --split-3 --origfmt
```
# 3. Assessing data quality with FastQC
[Here is a useful link](https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/02_assessing_quality.html)
```bash
fastqc --help                   # gives the options for running fastqc
fastqc *.fq                     # use a wildcard to open all .fq files in a directory (DON'T do this for lots of files!!!)
### example
cd /data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/
ls -l
fastqc 0103a*.fastq.gz
### This will create a few files that you can now view, e.g. with firefox or a web browser (the .html file)
```
## you can use a 'for' loop in UNIX to run FASTQC on all of your files, if they are in the same directory:
```bash
### make an output dir. I'm using the absolute path here, but if you are already in the taget dir, you can use the relative path
mkdir /data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/fastqc_output

### use an alias to identify the output dir
output=/data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/fastqc_output

### run the loop
for file in /data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/*.fastq
do
fastqc -f fastq -o ${output} ${file}
done
```
# 4. Quality and adapter trimming/filtering with bbduk
[BBDUK](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/)<br>
**Running bbduk:**
```bash

### Adapter trimming (do this first). Requires input of the adapter sequence, OR (here) a fasta file of the adapter(s)
bbduk.sh in=reads_R1.fq in2=reads_R2.fq  out=clean_R1.fq out2=clean_R2.fq ref=adapters.fa ktrim=r k=23 mink=11 hdist=1 tpe tbo

### This is fine for one pair of reads, but what if you want to trime/filter an entire directory of reads? 
### Use a FOR Loop!

for i in `ls -1 *_1.fastq | sed 's/_1.fastq//'`
do
bbduk.sh -Xmx1g in1=$i\_R1.fastq in2=$i\_R2.fastq out1=$i\_clean_R1.fastq out2=$i\_clean_R2.fastq ref=adapters.fa qtrim=rl trimq=10
done

### Move the cleaned reads to a new dir
mkdir clean_output
mv *clean* clean_output

### Now, you can run FastQC again on the cleaned reads to compare with unprocessed reads

### If we want to get fancy like above when we used FASTQC:

### make an output dir. I'm using the absolute path here, but if you are already in the target dir, you can use the relative path
mkdir /data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/clean_output

### use an alias to identify the output dir
output=/data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/clean_output

### Disclaimer: I have not tried this yet!!!!!
for i in /data/cbarrett/2020_07_06_C_striata_ISSRseq/FASTQ2x100_Generation_2020-07-03_20_49_50Z-276174951/*.fastq
do
bbduk.sh -Xmx1g in1=$i\_R1.fastq in2=$i\_R2.fastq out1=${output}/$i\_clean_R1.fastq out2=${output}/$i\_clean_R2.fastq ref=adapters.fa qtrim=rl trimq=10
echo ""${sample}" reads processed"
done
```




