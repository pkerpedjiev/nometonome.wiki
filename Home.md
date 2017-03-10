Creating the alignment:

```
FROM_GENOME=hg19
TO_GENOME=hg19

NUM_READS=100M
NUM_DUPS=100

READ_LENGTH=64


FILEID=${FROM_GENOME}_${TO_GENOME}.read_length_${READ_LENGTH}.reads_${NUM_READS}.dups_${NUM_DUPS}
echo "$(date) Started ${FILEID}.contacts.genome" >> status

zcat ~/data/genomes/${FROM_GENOME}.fa.gz \
   | python scripts/generate_reads.py \
   --read-length ${READ_LENGTH} \
   --num-reads ${NUM_READS}  - \
   | gzip > data/${FROM_GENOME}.${READ_LENGTH}.${NUM_READS}.fastq.gz
echo "$(date) Intermediate... generated reads ${FILEID}.contacts.genome" >> status

bwa aln ~/data/genomes/${TO_GENOME}.fa.gz \
    data/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.fastq.gz \
    | bwa samse -n ${NUM_DUPS} ~/data/genomes/${FROM_GENOME}.${TO_GENOME}.fa.gz - \
    data/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.fastq.gz \
    > aligned/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.fastq.sam


echo "$(date) Intermediate... aligned reads ${FILEID}.contacts.genome" >> status

cat aligned/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.fastq.sam \
    | python scripts/parse_sam.py - \
    ${FROM_GENOME} ${TO_GENOME} \
    > contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts

echo "$(date) Intermediate... parsed SAM ${FILEID}.contacts.genome" >> status
```

Experimental z-index based storage

```
/usr/bin/time python scripts/contacts_to_z_index.py contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts ${FROM_GENOME} ${TO_GENOME} | sort -nk1 > zindexed/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.sorted.zindexed


head -n 20 zindexed/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.sorted.zindexed |    /usr/bin/time python scripts/z_index_to_aggregated_hdf5.py - ${FROM_GENOME} ${TO_GENOME}
/usr/bin/time python scripts/z_index_to_aggregated_hdf5.py zindexed/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.sorted.zindexed ${FROM_GENOME} ${TO_GENOME}

cat contacts/${BASE_NAME}.${READ_LENGTH}.${NUM_READS}.contacts | chr_pos_to_genome_pos.py -e 5 -a ${BASE_NAME} | sort -k1,1n -k2,2n > contacts/${BASE_NAME}.${READ_LENGTH}.${NUM_READS}.contacts.genome
echo "$(date) Intermediate... converted SAM ${FILEID}.contacts.genome" >> status

```

Creating a cooler:

```
ASSEMBLY=hg19

NUM_READS=1000
READ_LENGTH=64

BIN_SIZE=256

workon env2

cooler makebins \
  ~/projects/negspy/negspy/data/${FROM_GENOME}/chromInfo.txt \
  ${BIN_SIZE} -o bins/${FROM_GENOME}.${BIN_SIZE}.bins

cooler csort -c1 1 -p1 2 -s1 3 \
  -c2 4 -p2 5 -s2 6 \
  ~/projects/negspy/negspy/data/${FROM_GENOME}/chromInfo.txt \
  contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts \
  -o contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted

cooler cload tabix \
  bins/${FROM_GENOME}.${BIN_SIZE}.bins \
  contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted \
  coolers/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.cool

cooler aggregate coolers/hg19.hg19.64.100M.cool
```