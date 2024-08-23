## Overview

1. Knowledge graph construction ([Repo](https://github.com/serratus-bio/virus-knowledge-graph))
    - virus sOTU detection in SRA Logan contigs
    - sOTU-sOTU similarity (from uCLUST) forms phylogenetic network
    - Parsing of SRA XML metadata field-value pairs of interest
    - Load metadata ontology and map parsed values

2. Metadata feature engineering ([Notebook](https://github.com/serratus-bio/virus-knowledge-graph/blob/main/jobs/graph_learning/notebooks/knowledge-propagation.ipynb))
    - Create sOTU features by encoding existing metadata associations and ontology

3. Metadata feature propagation
    - Propagate known sOTU features to sOTUs with unknown metadata associations using phylogenetic network

4. Virome classification
    - Analyze co-occuring sOTUs in viromes of interest (i.e. disease with plausible viral etiology)
    - Train and evaluate classifier on viromes using metadata features and co-occurence networks
    - Run classifier on all SRA runs to detect unlabled matching viromes

## Results

### Knowledge graph and dataset projections

[image of full KG schema]

[image of sOTU-sOTU p-network projection]

[image of sOTU-sOTU, sOTU-Metadata heterogenous projection]

### Metadata feature engineering

Problem:

Proposed experiment and evaluation:

[LPA results]

[Leiden results]

### Metadata feature propagation

Problem:

Proposed experiment and evaluation:

### Virome classification

Problem:

Proposed experiment and evaluation: