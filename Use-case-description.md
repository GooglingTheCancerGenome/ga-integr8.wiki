Goal: Ranking genomic structural variants associated with cancer by integrating function annotations.

Input-Steps-Output

1. Description of the annotation process for a first selection of two datasets (genes and TADs) that can be used to determine the best (meaning of best to be specified) setup (database type, optimization, ...) for annotation.

**Input**

Dataset: (add full TP gene set with 70000)
Description: 
Source: (add jupyter notebook)
Format: 

**Steps**

(needs more details)

1. Process SV input file (specify which file):
   - Sorting by chromosome 1, then chromosome 2. Numbers come before X and Y. Coordinates should be ascending 
     and the start position should come before the end position.

2. Annotate the SVs with gene-based features
   - Read dataset MP_Genelist_HGNC_v2.txt
   - Search for all genes within 2 Mb (before and after) of each SV (using the left-most start and right-most
     end)
   - Obtain the identifiers, pLI and RVIS scores, and HPO terms of these genes

3. Annotate the SVs with TAD-based features
   - Read tads.txt (describe this file, it is the processed file which merges the separate per-celltype files)
   - Compute which TADs each SV overlaps with (defining overlap as matching at least 1 bp)

4. Generating output (see output)

**Output**

Description: each row describes the genomic position of a structural variant and its associated annotations. 
Format: tab-separated (debatable)

Example:

`1	1736435	1736435	10	1843621	1843623	ID1,ID2,ID3	ENSG00000223972,ENSG00000222623	NA,1.35381157129201e-10	NA,96.68621701	HP:0001744,HP:0002721,HP:0001876`

Per-column description (within-column separation debatable):

Each SV has a list of all annotations, if there are multiple genes, these are for now reported on one line (not definite, can be updated where needed)

...




