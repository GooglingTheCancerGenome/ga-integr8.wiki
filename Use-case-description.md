Goal: Ranking genomic structural variants associated with cancer by integrating function annotations.

Input-Steps-Output

1. Description of the annotation process for a first selection of two datasets (genes and TADs) that can be used to determine the best setup (database type, optimization, ...) for annotation of large sets of SVs.

**Input**

For initial testing, a smaller test set can be used:

Dataset: TP.txt [ new set ]; TN.txt (TBA, derived from [IGSR](http://www.internationalgenome.org/))<br />
Description: list of 127 SVs [ 70,000 ] <br />
Source: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5307971/, SVs (multiple types) classified as 'pathogenic' from patients with ID. <br />
Format: tab-delimited<br />

Example:

`2	5	149016758	119485964	"-/+"`

Per-column description:

Column 1, 'Chromosome 1': first chromosome on which the SV is located (lower name always comes first)
Column 2, 'Chromosome 2': second chromosome on which the SV is located (Chromosome 1 is first sorted, then Chromosome 2)
Column 3, 'Position 1': breakpoint position on chromosome 1 (this dataset assumes the same start and end position)
Column 4, 'Position 2': breakpoint position on chromosome 2
Column 5, 'Orientation': orientation of the SV. Currently not used. 

Eventually, we will be using a larger set of true positives:

Dataset: (to be completed)<br />
Description: list of approximately 50000 pathogenic SVs of varying SV types, found in multiple patients with varying cancer types<br />
Source: In-house<br />
Format: tab-delimited<br />

**Steps**

1. Process SV input file (either of the files above should work):
   - Sorting by chromosome 1, then chromosome 2. Numbers come before X and Y. Coordinates should be ascending 
     and the start position should come before the end position.

2. Annotate the SVs with gene-based features
   - Read dataset MP_Genelist_HGNC_v2.txt
   - Search for all genes within 2 Mb (before and after) of each SV (using the left-most start and right-most
     end)
   - Obtain the identifiers, pLI and RVIS scores, and HPO terms of these genes

3. Annotate the SVs with TAD-based features
   - Read tads.txt (see datasets page for details)
   - Compute which TADs each SV overlaps with (defining overlap as matching at least 1 bp)

4. Generating output (see output)

**Output**

Description: each row describes the genomic position of a structural variant and its associated annotations. 
Format: tab-separated (debatable)

Example:

`1	1736435	1736435	10	1843621	1843623	ID1,ID2,ID3	ENSG00000223972,ENSG00000222623	NA,1.35381157129201e-10	NA,96.68621701	HP:0001744,HP:0002721,HP:0001876`

Per-column description (within-column separation character being debatable):

Column 1, 'Chromosome 1': name of the first chromosome on which the SV is located<br />
Column 2, 'Start 1': start position of the SV on the first chromosome<br />
Column 3, 'End 1': end position of the SV on the first chromosome<br />
Column 4, 'Chromosome 2': name of the second chromosome on which the SV is located<br />
Column 5, 'Start 2': start position of the SV on the second chromosome<br />
Column 6, 'End 2': end position of the SV on the second chromosome<br />
Column 7, 'Overlapping TADs': IDs of the TADs that the SV overlaps with<br />
Column 8, 'Nearby gene IDs': IDs of genes that are within 2 Mb of the SV<br />
Column 9, 'pLI': pLI score of the genes within 2 Mb<br />
Column 10, 'RVIS': RVIS score of the genes within 2 Mb<br />
Column 11, 'HPO': HPO terms that are associated with the genes within 2 Mb. <br />


The first 6 columns are related to the SV, which are directly extracted from the input file. The rest of the columns represent annotations. 


