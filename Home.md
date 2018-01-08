Welcome to the blast_CAZymes wiki!

***

Prepare water metagenome
Metagenomes were sequenced by JGI. Files were downloaded from IMG as zipped filer. The zipped directory contains two separate directories (Helgoland_spring_X and Helgoland_spring_XX).
I copied the filtered reads: YYYMMDD-IDNumber.BARCODE.filter-METAGENOME.fastq.gz from the zipped file

sequenced:
insert site 240 +/-35
2x150 PE reads

input: interleaved unfiltered reads 
201603XX,20160419,20160517

`for i in $(ls);`
`do reformat.sh in="$i" out="$i".fasta;`
`done`

`mkdir fasta`
`mv *fasta ./fasta`
`cd fasta`


`for i in $(ls);`
`do bbmerge.sh in="$i" interleaved=true out="$i".merged.fasta qtrim=t trimq=15 overwrite=t merge=t minoverlap=12;`
`done`


`mkdir merged`
`mv *merged* ./merged`
`cd merged`

`for i in $(ls);`
`do reformat.sh in="$i" out="$i"subs.fasta reads=4000000;`
`done`

`mkdir subs`
`mv *subs* ./subs`
`cd subs`

Then do ORF prediction and protein translation using FragGenScan ...
`for i in $(ls); do /bioinf/software/fraggenescan/fraggenescan-1.19/run_FragGeneScan.pl -genome="$i" -out="$i"_ORF.fasta -complete=0 -train=illumina_10 -thread=20; done`
`mkdir FragGeSc`
`mv *ORF* ./FragGeSc`



***


Prepare sed metagenome
sequenced:
insert site 500-600
2x250 PE reads
each sample was sequenced in two separate runs (428/424)
sample A, B, C, D

`for i in $(ls);`
`do reformat.sh in="$i" out="$i".fasta;`
`done`

mkdir fasta
mv *fasta ./fasta
cd fasta

trim sedimentary metagenomic reads as the water metagenomic reads and the metatranscriptomic reads were trimmed
In contrast to the water column reads, these reads are not mergable

`for i in $(ls);`
`do bbmerge.sh in="$i" interleaved=true outu="$i".merged.fasta qtrim=t trimq=15 overwrite=t merge=f;`
`done`

`mkdir merged`
`mv *merged* ./merged`
`cd merged/`

Now all single merged files need to be concatenated into one file that is named after sequenced nucleic acid, origin, and Date

`cat *A* >sed_DNA_20160317.fasta`
`cat *B* >sed_DNA_20160420.fasta`
`cat *C* >sed_DNA_20160524.fasta`
`cat *D* >sed_DNA_20160524_deep.fasta`

`mkdir cat`
`mv *DNA* ./cat/`
`cd cat/`



`for i in $(ls *.fasta);`
`do reformat.sh in="$i" out="$i"subs.fasta reads=4000000;`
`done`

`mkdir subs`
`mv *subs* ./subs/`
`cd subs/`


`for i in $(ls);`
`do /bioinf/software/fraggenescan/fraggenescan-1.19/run_FragGeneScan.pl -genome="$i" -out="$i"_ORF.fasta -complete=0 -train=illumina_10 -thread=20;`
`done`


`mkdir ORF`
`mv *ORF* ./ORF/`
`cd ORF/`
the faa file is the one with the amino acid sequence

`mkdir AA`
`mv *faa ./AA/`
`cd AA/`


# select only "long" reads of the data set
# input protein translated reads
# the nucleotides were at max 234 bases which equals to 78AA. I therefore chose to only look at transcript reads with a length of 200-234nt/66-78 AA

`for i in $(ls); do `
`perl /bioinf/home/dproband/scripts/Fasta_by_length.pl "$i" 66 78 "$i".sort`
`;done`

`mkdir sort`
`mv *sort ./sort/`
`cd sort/`

# subset reads
# find out lowest number of reads manually. Fill in automatically later

`for i in $(ls); do `
`reformat.sh in="$i" out="$i".sorted.subs.fna reads=2148040;`
`done`

 













***
transcript reads were processed the same
***

# check number of reads for each data set

# water_metagenomes ()
# found here /bioinf/home/dproband/01_Settlingbloom_Transcriptomics/AfterThesisSubmissin/sed_metagenomes/AA$ ls
#sed_DNA_20160317.fastasubs.fasta_ORF.fasta.faa:4027085
#sed_DNA_20160420.fastasubs.fasta_ORF.fasta.faa:4012072
#sed_DNA_20160524_deep.fastasubs.fasta_ORF.fasta.faa:4001635
#sed_DNA_20160524.fastasubs.fasta_ORF.fasta.faa:2437701


# sed_metagenomes ()
