## Past experiments and their problems

Link prediction on virus-host associations

- Problem 1: many ways to model the same task (link prediction, node classification, community detection). Avoid too much focus on method and problem modelling, instead devise hypothesis and crucial test to narrow down optimal approach
- Problem 2: heavy sample bias in dataset, handled poorly by contrastive learning in link prediction training
- Problem 3: unclear initial features for sOTUs, using topology alone (node2vec/hashgnn) was not specific enough for classifying minority classes. Certain resampling approaches to handle sample bias can make this worse.

Label propagation on tissue and organism label

- Problem 4: LPA doesn't handle multi-labels to capture multiple sOTU-metadata associations
- Problem 5: testing on simple subsets vs. true representation of data (mixed organisms with unknown overlaps)
- Problem 6: significance weighted propagation not properly evaluated, unclear if simpler strategies perform better/worse
- Problem 7: incorrect predictions have similar labels, ontology can be overly granular

## Proposed hypothesis and experiments

**Hypothesis 1:** Feature encoding metadata using communities instead of single nodes will not result in a loss of biological information but will reduce feature dimension.

**Crucial experiment:** Run community detection on Run->Metadata projection, manually inspect output community labels of set of labels.

This feature engineering step is an implicit part of testing hypothesis 2. A reduced set of labels allows encoding metadata using [multi label binarizer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MultiLabelBinarizer.html), which can be used as sOTU features when stacked together. This will help resolve problems 3, 4 and 7.

We can test [various algorithms](https://neo4j.com/docs/graph-data-science/current/algorithms/community/). We generally want something that works well without needing to adjust hyperparamters for different metadata types.

---

**Hypothesis 2:** There is homophily of metadata features in the [phylogenetic network](https://github.com/serratus-bio/open-virome/wiki/Phylogenetic-Network).

**Crucial experiment:** Directly measure various homophily definitions of different metadata types. Compare to baseline homophily measure using taxonomy labels (species, order, family, etc.) which are expected to have strong homophily.

This experiment allows us to better understand how to model the data and which algorithms to use in the case that there's heterophily for all or some of the metadata. This will help resolve problems 1, 5, and 6.

---

**Hypothesis 3:** Network-based imputation of metadata outperforms traditional network-free methods.

**Crucial experiment:** Compare various network and network-free imputation methods. Use standard approach of masking labels and evaluating F1-score, precision@k and recall@k of predicted missing labels.

Based on previous results, we should be able to better model the data and prediction methods. This can be compared to popular network-free imputation methods, like MICE (Multivariate Imputation by Chained Equations).

---

**Hypothesis 4:** Metadata features and sOTU co-occurrence allow classifying viromes of a virus related disease/phenotype.

**Crucial experiment:** Pending. Train binary classifier on phenotype dataset using sOTU co-occurrence (virome) and metadata features.

This could segway into the application of GNN node embeddings in a virome graph classifier. If performant, we can apply the classifier to surface runs that aren't explicitely labelled to better characterize the phenotype.

---

## Appendix

### Homophily

[Network homophily](https://pytorch-geometric.readthedocs.io/en/2.3.0/modules/utils.html#torch_geometric.utils.homophily) are measures that characterize how likely nodes with the same label are near each other in a graph.

_Edge homophily ratio_ is the fraction of edges in a graph which connects nodes that have the same class label:

$$\frac{| \{ (v,w) : (v,w) \in \mathcal{E} \wedge y_v = y_w \} | } {|\mathcal{E}|}$$

_Node homophily ratio_ is edge homophily normalized across neighborhoods:

$$\frac{1}{|\mathcal{V}|} \sum\_{v \in \mathcal{V}} \frac{ | \{ (w,v) : w \in \mathcal{N}(v) \wedge y_v = y_w \} | } { |\mathcal{N}(v)| }$$

_Class insensitive edge homophily ratio_ is edge homophily modified to be insensitive to the number of classes and size of each class:

$$\frac{1}{C-1} \sum_{k=1}^{C} \max \left(0, h_k - \frac{|\mathcal{C}_k|} {|\mathcal{V}|} \right)$$

Homophily is a strong condition for most traditional community detection algoriths, like LPA. For Graph neural networks, this is a popular area of research that can be resolved in various ways depending on the properties of the data.

> Feature Propagation with 99% of features missing performs similarly to the case when all the features are known. As the homophily decreases, the gap between the two widens to become extremely large in the case of zero homophily [ref](https://arxiv.org/pdf/2111.12128)

This research suggests that GCNs can handle heterophily so long as the node degrees are high and the distributions of relationships are distinct between labels. This may mean augmenting/resampling our phylogenetic network between many-to-many and a classical tree structure:

> In heterophilous graphs, if the neighborhood distribution of nodes with the same label (w.l.o.g. c) is (approximately) sampled from a fixed distribution D_c, and different labels have distinguishable distributions, then GCN can excel at SSNC, especially when node degrees are large. [ref](https://openreview.net/pdf?id=ucASPPD9GKN)

### Background and related work

1. Knowledge graph construction

   - Virus palmprints and sOTUs extracted from SRA Logan contigs
   - sOTU-sOTU similarity relationships generated from uCLUST
   - Metadata ontology ETL (NCBI, Brenda tissue ontology, Biome, etc.)
   - Metadata field-values parsed from SRA XML and mapped to ontology

2. Datasets/Graph projections

   - sOTU-sOTU Run co-occurrence network
   - sOTU-sOTU phylogenetic network
   - sOTU-Run-Metadata virome network
   - sOTU-Domain pangenome network
   - virome-virome hypervirome network

3. sOTU features and embeddings

   - Create sOTU features using metadata associations and metadata ontology
   - Create sOTU encodings using topology of pfam domains (node2Vec)
   - Create sOTU encodings using topology and structual embeddings of pfam domains (ESM2, GraphSage)

4. sOTU-Metadata prediction

   - Label propagation: propagate single label of significant sOTUs in virome onto phylogenetic network
   - Community detection: Form unsupervised communities with common labels in sotu-metadata network
   - Feature propagation: propagate all encoded metadata as sOTU features onto phylogenetic network
   - Link prediction: Train supervised model to predict missing associations between sOTUs and metadata using embeddings
