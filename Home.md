Creating a cooler:

```
FROM_GENOME=hg19
TO_GENOME=hg19

NUM_READS=1000
READ_LENGTH=64

workon env2
cooler csort -c1 1 -p1 2 -s1 3 \
  -c2 4 -p2 5 -s2 6 \
  ~/projects/negspy/negspy/data/hg19/chromInfo.txt \
  contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts \
  -o contacts/${FROM_GENOME}.${TO_GENOME}.${READ_LENGTH}.${NUM_READS}.contacts.sorted
```