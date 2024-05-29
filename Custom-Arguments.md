#### Keeping temporaries:

For not deleting temporaries after conclusion use the argument: `-rm`

#### Merge level:

For decide which philogetic level is going to be use, between family or genus, use the argument: `-ml --merge_level`

![limite_merge_figura](https://github.com/WallauBioinfo/EEfinder/assets/76237031/08c9cf46-88f7-46c0-b86f-b3394879ce7b)

#### Range junction:

You can choose the range for cleaning redundant hits on the similarity analysis with the argument: `-rj --range_junction`

![range_junction](https://github.com/WallauBioinfo/EEfinder/assets/76237031/a0e3b818-9eb2-4ef3-8401-231c25e0c2c0)

#### Modify min lenght of contigs:

In EEfinder, you can choose the minimum lenght of contigs that BLAST/DIAMOND is going to use with the argument: `-ln --lenght`

#### Modify flank lenght:

You can choose the lenght of flanking regions going to be extracted with the argument: `-fl --flank`

#### Modify merge lenght:

There are the possibility to change the lenght for merging elements in EEfinder: `-lm --limit`

#### Name your prefix:

You can name the prefix that EEfinder is going to use to create your output files with: `-pr --prefix`
We suggest to use the name of the genome with the name of the assembly like: **Ae_aeg_Aag2 for Aedes _aegypti_/Aag2**