# Determining the presence of taurine related genes in *Mytilus californianus*

This is a README for my BIOL589/FinalProject Script I have developed for this class. It has code needed to rewrite fasta files and BLASTP agaisnt your own reference database.

### Purpose
This code is to transform a preexisting transctiptome file into a new FASTA that can then be blasted for genes of interest. This script should be relatively interchangeable with any files, with the intent of rewriting a file with only relevant information. The files used in my code have not been attached as they are very large and could not be uploaded to GitHub. One thing to be mindful of, this specific code used both Python and bash kernels, so be mindful of your syntax as you bounce between them. 

### Setup
To run this script, you need to make sure to install a conda environment becuase it is a Python script. Once loaded, it is important to also import the csv modules into the current environment you're working in to use the csv reader and writer commands. 

The csv module is already built into Python, so it only needs to be imported with ``` import csv ```. 

``` module load blast_wise
import csv
import re
count = 0

with open ("input") as file, open ("output", "w") as fileout:
    reader = list(csv.DictReader(file, delimiter="\t"))
    # writer = csv.writer(fileout, delimiter="\t")
    # writer.writerow(["gene_id", "transcript_id", "peptide"])
    
    for line in reader:
        query_lines = line["#gene_id"], line["transcript_id"], line["peptide"]
        gene = line["#gene_id"] 
        tran_id = line["transcript_id"]
        seq = line["peptide"]
        header = gene + '-' + tran_id
        short_header = header[:30]+ '-' + str(count)
        if seq == "":
            continue
            
        #print(query_lines)
        #writer.writerow(query_lines)
        fileout.write(f'>{short_header}\n{seq}\n')
        count += 1
```
Once the file has been modified or written to your desire, you will need to switch to either your local terminal or bash kernel to run any Unix commands. It is also recommended to write a slurm script to submit the BLAST job as the files are quite big. 


### Input
The input file I used was a transcriptome file in txt format and I parsd out the columns needed for my output. The script should be interchangeable with any file type that is tab delimited or in csv format. 

### Usage
The best thing I can reccomend for this script is to run a dummy file while you are troubleshooting. My original input file was 804Mb and it made it impossible to print any lines to screen without crashing my kernal. I made a "short" file that only had the first 10 lines of my original, and used that to work my way through my code. I then went back and re ran it all with my actual input and output files and was able to get it to work. 

### Output
The final output for this code should be a smaller file that contains only the data needed. In my case, it has the three columns of data that I needed, which I can now use in BLAST much easier. It helped reduce the noise of extra data and make it smaller and easier to store. I wrote my outputs as FASTA files, but any format would work depending on the goal. 

### Tips
Make sure to be mindful of the csv reader and writer! It is helpful but can be tricky if not set up properly. 

I would also recomend making your own databse that can be used as your BLAST reference, it helps consolidate your query sequences and make for a cohesive BLAST search. 

``` makeblastdb -in [input_file] -dbtype prot -parse_seqids ```
``` blastdbcmd -db [input_file] -entry [input_sequence] ```
