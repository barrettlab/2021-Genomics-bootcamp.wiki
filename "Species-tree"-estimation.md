1. Build gene trees with [IQtree2](http://www.iqtree.org/#download)
2. Estimate "species tree" with [ASTRAL5](https://github.com/smirarab/ASTRAL/blob/master/astral-tutorial.md#installation)
3. Summarize concordance and conflict with [phyparts](https://bitbucket.org/blackrim/phyparts/src/master/)
4. make figure with ['phypartspiechatrts.py'](https://github.com/mossmatters/phyloscripts/tree/master/phypartspiecharts)


## install iqtree2

```bash
### cd /usr/local/bin
### sudo wget https://github.com/iqtree/iqtree2/releases/download/v2.1.3/iqtree-2.1.3-Linux.tar.gz
### tar -xvf iqtree-2.1.3-Linux.tar.gz
### cd /iqtree-2.1.3-Linux/bin
### sudo chmod 777 iqtree2
### sudo cp iqtree2 ../..
### cd /data/cbarrett/hybpiper_test
```

## 1. Check to see if iqtree is in path and works
```bash
iqtree2
```

Fasta alignments stored in a directory called 'fastas'

Command to run model selection separately for each locus and generate gene trees, using 28 cores and 1000 ultrafast bootstraps

This might take a while, so sit tight, or go do something else!

```bash
nohup iqtree -S fastas --prefix loci -nt 28 -bb 1000 &
```

## 2. Run astral-5

[ASTRAL 5 tutorial and GitHub page](https://github.com/smirarab/ASTRAL/blob/master/astral-tutorial.md#installation)

```bash
java -jar /usr/local/src/ASTRAL/astral.5.7.8.jar -i loci.treefile --outgroup CghiesbreghtianaOUT -o loci_astral.tre 2> astral_log_loci.log
```


## 3. Run phyparts

[See the following tutorial link](https://github.com/mossmatters/KewHybSeqWorkshop/blob/master/Phylogenomics.md)
[And](https://www.sunmiao.name/post/phypartspiecharts/)
[PhyParts link](https://bitbucket.org/blackrim/phyparts/src/master/)

```bash
java -jar /usr/local/bin/phyparts/target/phyparts-0.0.1-SNAPSHOT-jar-with-dependencies.jar -a 1 -v -d loci.treefile -m loci_astral.tre -o output_name

### -a = the type of analysis
### -v = verbose
### -m = target "species tree" from ASTRAL
### -d = directory with gene trees; here it is just a single phylip file of all 749 trees

```

## 4. Run 'phypartspiecharts.py' to summarize pie charts on the "species tree"

[phypartspycharts.py script](https://github.com/mossmatters/phyloscripts/blob/master/phypartspiecharts/phypartspiecharts.py)

```bash
python3 phypartspiecharts.py loci_astral.tre output_name 749

### specify target "species tree"
### include output name from phyparts (I just used "output name")
### specify the number of genes, here it is 749
```