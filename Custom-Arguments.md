#### Keeping temporary files:

For not deleting temporary files after conclusion use the argument flag `-rm`.

### Merge elements

Since endogenous viruses represent ancestral integrations, and the regions of endogenous elements may undergo various modifications such as deletions or insertions, the current taxonomic levels might not accurately reflect the original classification of the ancestral virus. To address this, we implemented two arguments that allow the user to merge fragmented elements.

#### Modify merge length:

It is possible to adjust the length for merging elements in EEfinder using the `-lm` or `--limit argument`. This value will be applied to merge two or more endogenous elements of the same taxon (as defined by the --merge_level argument) within a specific range.

#### Merge level:

To select which taxonomic level (family or genus) to use for merging, use the argument `-ml` or `--merge_level`. See the example below.

![SupFig1](https://github.com/user-attachments/assets/db3c97de-af45-49e3-a8b5-09cf247a0977)


#### Range junction:

You can specify the range for cleaning redundant hits during the similarity analysis using the argument `-rj` or `--range_junction`.


<img width="3507" height="2170" alt="text30-4-9" src="https://github.com/user-attachments/assets/7920bbdc-9923-4a91-a1d1-a01dc5f91682" />

The range junction is applied to the BLAST results. The filter is based on the query name and the start and end ranges of the query. Below is an example of the range junction effect:

INPUT:

| qseqid       | sseqid   | pident | length | mismatch | gapopen | qstart | qend   | sstart | send | evalue   | bitscore |
| ------------ | -------- | ------ | ------ | -------- | ------- | ------ | ------ | ------ | ---- | -------- | -------- |
| aag2_ctg_162 | AAC97621 | 30.636 | 173    | 108      | 3       | 130612 | 130100 | 132    | 294  | 2.43e-08 | 69.7     |
| aag2_ctg_162 | AAU10897 | 23.611 | 216    | 163      | 2       | 130717 | 130073 | 134    | 348  | 2.52e-10 | 75.3     |
| aag2_ctg_162 | AOC55195 | 24.535 | 269    | 197      | 4       | 130864 | 130073 | 84     | 351  | 4.49e-11 | 77.8     |

OUTPUT:

| qseqid       | sseqid   | pident | length | mismatch | gapopen | qstart | qend   | sstart | send | evalue   | bitscore | sense |
| ------------ | -------- | ------ | ------ | -------- | ------- | ------ | ------ | ------ | ---- | -------- | -------- | ----- |
| aag2_ctg_162 | AOC55195 | 24.535 | 269    | 197      | 4       | 130073 | 130864 | 84     | 351  | 4.49e-11 | 77.8     | -     |

As shown in the example, both matches (sseqids AAC97621 and AAU10897) represent the same region as AOC55195. Therefore, EEfinder removes the first two due to redundancy.

#### Modify min lenght of contigs:

In EEfinder, you can specify the minimum length of contigs that BLAST/DIAMOND will use with the argument `-ln` or `--length`.

#### Modify flank lenght:

You can specify the length of the flanking regions to be extracted using the argument `-fl` or `--flank`.

#### Name your prefix:

You can name the prefix that EEfinder will use to create your output files with: `-pr --prefix`
We suggest using the name of the genome with the name of the assembly like: **Ae_aeg_Aag2 for Aedes _aegypti_/Aag2**