### Goals
Produce statics that describe the relationship between host codon bias and the phage codon bias: 
1. Produce bacterial HEG codon bias data of a designated bacterial genome using the existing [Bacteria Codon Bias web tool](http://www.cbdb.info/). 

2. Produce phage codon bias statistics for a designated phage genome that mirror those produced previously for a designated bacterial genome. 

3. Output phage-host codon correspondence calculations representative of the similarity or difference between the phage and host codon bias statistics. 

### Existing Bacteria Codon Bias Tool

Our phage-host codon compatibility pipeline is built as an additional feature to the existing tool listed above, therefore, all dependencies listed for the original tool are also required for our pipeline.

Existing tool details: https://github.com/BrianDehlinger/DCB-Dynamic-Codon-Biaser.git

### Proposed Solution
**User Inputs:**
* Bacterial CDS nucleotide fasta file
* Phage CDS nucleotide fasta file

**Workflow Overview:**

![PHCC_workFlow](https://user-images.githubusercontent.com/49316983/112046986-ae066f80-8b1a-11eb-8250-fca86352af6b.png)

**Pipeline Steps:**
1. Parse the fasta CDS nucleotide sequence of the designated bacteria and phage from NCBI 
2. Determine the bacterial codon bias (from HEGs) (via methods from [Bacteria Codon Bias web tool](http://www.cbdb.info/))
3. Calculate each phage gene's codon bias (compared to the HEG codon bias of bacteria)
4. Compare global phage and bacterial codon biases via Pearson Correlation Coefficient:

> ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/435a23c499a2450f0752112e69a9b808336a7cce)

6. Output calculation results into a .txt file


### Dependencies:

**Linux OS**

**DIAMOND** (determine bacterial HEGs)

**Python3 with:**

    Biopython: https://biopython.org/
    Pandas: https://pandas.pydata.org/
    NumPy: https://www.numpy.org/
    Prodigal: https://github.com/hyattpd/Prodigal/wiki/installation (prokaryotic protein-coding gene prediction)
    BeautifulSoup4: https://www.crummy.com/software/BeautifulSoup/bs4/doc/#installing-beautiful-soup (tool used for CDS fasta file fetching)
    flask: http://flask.pocoo.org/ (used to integrate tool with online interface)
    flask-bootstrap installable via pip3 install flask-bootstrap (used to integrate tool with online interface)
    requests module installable via pip3 install requests (used to integrate tool with online interface)



### Specific Stepwise Pipeline Plan 

**User inputs:**

Option 1:

    Flag: bacterial codon bias only 
    Arg: bacterial genome file or accession 

Option 2:

    Flag: phage and bacterial bias correlation 
    Args: bacterial genome file + phage genome file


**Method (Opening + Trimming phage input genome):**

    Obtain phage genome via biopython Entrez.fetch() -- (if accession input) 
        Read in fasta – if seq file 
        Parse CDS fasta and separate into a list of genes containing the gene ID and DNA seq 
    Return: List of genes 


**Method (Calculate Bacteria Codon Bias):** 

    Already implemented in existing Bacteria Codon Bias tool:
        For each HEG, determine codon presence and store in dictionary 
        For all genes, determine codon presence and store in dictionary 
        Determine the codon bias within the HEGs (using the two stats) 
    Return: bacteria codon frequency dictionary 

 
**Method (Compare phage codon frequencies to host’s HEG codon frequencies):** 

    Phage codon frequency:
        For each phage CDS, determine codon frequencies and store in dictionary 
    Return: phage codon frequency dictionary 
 
    Comparison to bacterial HEG codon frequency:
        Compare phage codon frequency to bacterial HEG frequencies 
    Return: (data structure containing differences) 

 
**Method (Calculate various statistics about codon correlations):**

    Calculate the relative codon frequency of each phage gene compared to overall codon bias of host:
    Return: dictionary of {gene ID: stat} 

    Calculate global codon bias correlation between host HEGs and phage genes:
        Compare the two dictionaries of codon frequency 
        Pearson correlation coefficient 
    Return: stat 


**Method (Output statistics):**

    Output format:
        Global correlation of codon bias of all phage genes to bacterial HEGs (Pearson correlation coefficient) 
        Phage gene, correlation of codon bias between phage gene and bacterial HEGs (Pearson correlation coefficient)
    Return: out.txt containing info above


***


**Tool Citations:**

1. Buchfink B, Xie C, Huson DH. Fast and sensitive protein alignment using DIAMOND. Nat Methods. 2015 Jan;12(1):59-60.