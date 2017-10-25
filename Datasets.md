**Core data sources**
- our current use case

**Genes**

Dataset: MP_Genelist_HGNC_v2.txt
Description: List of all protein-coding genes and pre-selected gene annotations
Source: in-house (HPC)
Format: tab-separated

Example:

`DDX11L1	100287596	ENSG00000223972		1	11869	14412	1		11869	NA	NA	NA	NA	NA	0	0`

Per column description:

 ...


**TADs** 

Dataset: tads/*.txt
Description: List of all TADs across multiple cell types
Source: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5478386/
Format: tab-separated

Example:

`chr10	4880000	4920000`

Per column description:

...




**Potential data sources**

**Regulatory elements:**
- (\!) Promoters -> ENCODE 
- (\!) Enhancers -> ENCODE
- Repressors

**3D conformation:**
- (\!) Hi-C loops -> ENCODE (https://www.encodeproject.org/search/?type=Experiment&assay_title=Hi-C), hdf5 format
- (\!) TADs -> ENCODE (https://www.encodeproject.org/search/?type=Experiment&assay_title=Hi-C), bed format
- CTCF sites
- Virtual 4C

**Epigenetics:**
- Methylation marks
- Accessibility (DNase I hypersensitivity)

**Genes:**
- Gene locations and annotations
- Conservation (GERP)

**Expression:**
- Gene expression / eQTL

**Networks:**
- Pathways
- PPI networks

**Phenotype:**
- (\!) HPO terms -> http://human-phenotype-ontology.github.io/, ontologies available, OBO/OWL format

**Other:**
- CADD scores?

**Tools:**

**References:**
- [Common file formats](https://www.encodeproject.org/help/file-formats/) used by the ENCODE Consortium

Example for describing data sources: https://github.com/candYgene/pbg-ld/wiki/SGN-tomato-data-description