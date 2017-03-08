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
  ~/projects/negspy/negspy/data/hg19/chromInfo.txt \
  contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts \
  -o contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted

cooler cload tabix \
  bins/${FROM_GENOME}.${BIN_SIZE}.bins \
  contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted \
  coolers/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted
```