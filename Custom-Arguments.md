#### Keeping temporay files:

For not deleting temporary files after conclusion use the argument flag `-rm`.

### Merge elements

Considering that endogenous viruses represents ancestral integrations, and that the region of endogenous element may undergo different modifications such as deletions or insertions, and that the current taxonomic levels could not represent the original taxonomic level of the ancestral virus, we implemented two arguments that the user can set do merge fragmented elements.

#### Modify merge lenght:

There are the possibility to change the lenght for merging elements in EEfinder: `-lm --limit`. This value will be applied to merge two or more endogenus element of the same taxon (defined in `--merge_level` argument) in a specific range.

#### Merge level:

For decide which taxonomy level is going to be use, between family or genus, use the argument: `-ml --merge_level`. See the example bellow.

![limite_merge_figura](https://github.com/WallauBioinfo/EEfinder/assets/76237031/08c9cf46-88f7-46c0-b86f-b3394879ce7b)


#### Range junction:

You can choose the range for cleaning redundant hits on the similarity analysis with the argument: `-rj --range_junction`. 

![range_junction](https://github.com/WallauBioinfo/EEfinder/assets/76237031/a0e3b818-9eb2-4ef3-8401-231c25e0c2c0).

The range junction is applied in the blast results. The filter is applied by query name and query start and end ranges, an example of the range junction effect:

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

As in the example, both matches (sseqids AAC97621 and AAU10897) represents the same region that the AOC55195, so the EEfinder removes the first two ones owing the redundance.

#### Modify min lenght of contigs:

In EEfinder, you can choose the minimum lenght of contigs that BLAST/DIAMOND is going to use with the argument: `-ln --lenght`

#### Modify flank lenght:

You can choose the lenght of flanking regions going to be extracted with the argument: `-fl --flank`

#### Name your prefix:

You can name the prefix that EEfinder is going to use to create your output files with: `-pr --prefix`
We suggest to use the name of the genome with the name of the assembly like: **Ae_aeg_Aag2 for Aedes _aegypti_/Aag2**