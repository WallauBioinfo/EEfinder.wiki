For bacterias you can use the addicional script **bac_retriever.py**, on the folder **accessory_scripts/**, that create the table with the proteins you choose.

```bash
python bac_retriever.py -in <fasta_with_bac_protein> -em <your_email_associated_to_ncbi_account> -key <your_ncbi_api_key>
```

This script will automatically recovery the accession ID present on fasta header and will create a tabular file with the same structure of the `virus_subset.tsv` test example, with the bacterial metadata information.