# Human cytomegalovirus (HCMV) Strain Merlin Genome Analysis

## Introduction 
This python script was created as part of the Data Science and Machine Learning taught module of the SWBio DTP. This script analyses the genome sequence of human cytomegalovirus strain Merlin, obtained from the National Centre for Biotechnology Information (NCBI) database. This script explores the genomic statistics including genome length, nucleotide composition, and base pair content. Additionally, this script assesses restriction enzyme sites for EcoRV, HindIII, and BamHI within the Merlin genome. As part of this, the fragment sizes, locations, and lengths are also calculated for each of the enzymes. 

## Contents
### Dataset
For this analysis, the complete genome sequence of HCMV strain Merlin was obtained from the NCBI database [NCBI](https://www.ncbi.nlm.nih.gov/nuccore/NC_006273). The genome sequence was downloaded as a FASTA file.

### Script
The `Individual project.ipynb` script contains the code to analyse the genome sequence, which was imported into Python using a Jupyter Notebook interface. 

## What the Script does
**1. Imports the genome sequence**

- Reads the genome sequence from a downloaded FASTA file, using the variable `filename`
- Any genome sequence in FASTA format can be analysed by changing the filename variable to specify the sequence of interest. 

**2. Calculates basic genomic statistics**
- Calculate the total length of the sequence.
- Calculates the adenine/thymine and guanine/cytosine contents.
- Calculate nucleotide composition.

**3. Identifies restriction enzyme sites** 
- Identifies EcoRV, BamHI, HindIII restriction sites within the sequence.
- Highlights the positions of each restriction site.

**4. Calculates restriction enzyme fragment information**
- Calculates the predicted DNA fragment lengths from each restriction site for each enzyme.
- Shows the distribution of fragment length.

**5. Produces graphical representation**
- Generates a boxplot comparing the predicted fragment length for the three restriction enzymes.

## How to run the code

### 1. Download the files
- Download the `Merlin.fasta' sequence and the 'Individual project.ipynb' script from this Github repository.
- Save both files in the same folder.

### 2. Opening a Jupyter notebook
1. Open a terminal or command prompt.
2. Ensure `uv` and Python are both installed.
3. Navigate to the folder the files are contained in.
4. Launch JupyterLab using `uv run jupyter lab`
5. Open the `Individual project.ipynb` notebook. 

### 3. Run the script
- Ensure the `filename` variable matches the name of the FASTA sequence file.
- Run the code sequentially starting from the the top cell, in order to reproduce the analysis. 
