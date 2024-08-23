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
    - Set up dataset of co-occuring sOTUs in sequences of interest (i.e. disease with plausible viral etiology)
    - Train and evaluate classifier on viromes using existing and propagated metadata features
    - Run classifier on all SRA runs to detect unlabelled matching viromes for further characterization

## Knowledge graph and dataset projections

[image of full KG schema]

[image of sOTU-sOTU p-network projection]

[image of sOTU-Metadata heterogenous projection]

## Metadata feature engineering

**Problem:** There are a large number of metadata values for any given field, which makes one-hot encoding ineffective. Metadata values are not completely discrete nor ordinal but have some topology based on an ontology. A given sOTU can have multiple associations for a given field with more observations indicating a stronger affinity.

**Proposed experiment and evaluation:** Given an sOTU feature encoding, accurately decode and return original known associations. Decoding is necessary since we want to be able to interpret results of feature propagation.

[Node2Vec results]

[HashGNN results]

[LPA results]

[Leiden results]

## Metadata feature propagation

**Problem:**

**Proposed experiment and evaluation:**

## Virome classification

**Problem:**

**Proposed experiment and evaluation:**