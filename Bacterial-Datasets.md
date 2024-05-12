For bacterias you can use the addicional script **bac_retriever.py**, on the folder **accessory_scripts/**, that create the table with the proteins you choose.

```bash
python bac_retriever.py -in <fasta_with_bac_protein> -em <your_email_associated_to_ncbi_account> -key <your_ncbi_api_key>
```

This script will automatically recovery the accession ID present on fasta header and will create a tabular file with the same structure of the `virus_subset.tsv` test example, with the bacterial metadata information.

##### Disclaimer

Your bacterial protein fasta file **should** have sequences recovered from NCBI protein databases, and the sequences **should** have the same header pattern (starting with NCBI access protein code).

##### Email and APIkey

You have to register on NCBI and create an APIkey, for the APIkey go on **Account Settings** and find **API Key Management** to create your APIkey

![image](https://github.com/WallauBioinfo/EEfinder/assets/16391255/cc40c687-c793-4001-baec-2ac80d01e8e4)
