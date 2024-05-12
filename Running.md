#### Test files:

There are some test files in the folder `test_data_dev`:

Argument|Test file
| --- | --- |
fasta_genome|Ae_aeg_Aag2_ctg_1913.fasta
virus_proteins_table|virus_subset2.csv
virus_db|virus_subset.fa
host_protein_db|filter_subset.fa

#### Test line:

```bash
eefinder -in test_files/Ae_aeg_Aag2_ctg_1913.fasta -mt test_files/virus_subset.csv -db test_files/virus_subset.fa -bt test_files/filter_subset.fa -od . -id
```
#### Default line:

```bash
eefinder -in <fasta_genome> -mt <virus_proteins_table> -db <virus_db> -bt <host_protein_db> -od . -id
```

#### Default line (DIAMOND):

You can choose which mode of DIAMOND you want to use between:
- fast
- mid-sensitive
- sensitive
- more-sensitive
- very-sensitive
- ultra-sensitive

Using 'fast' mode as example:

```bash
eefinder -in <fasta_genome> -mt <virus_proteins_table> -db <virus_db> -bt <host_protein_db> -od . -md fast -id
```