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

## Evaluation

### Metadata feature evaluation

### Virome classification evaluation


## Results

## Proposed experiments