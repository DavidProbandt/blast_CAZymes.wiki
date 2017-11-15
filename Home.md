Welcome to the blast_CAZymes wiki!

Prepare water metagenome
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

Then do ORF prediction and protein translation using FragGenScan ...
`for i in $(ls);`
`do /bioinf/software/fraggenescan/fraggenescan-1.19/run_FragGeneScan.pl -genome="$i" -out="$i"_ORF.fasta -complete=0 -train=illumina_10 -thread=20;`
`done`
`mkdir FragGeSc`
`mv *ORF* ./FragGeSc`

.. and prodigal

