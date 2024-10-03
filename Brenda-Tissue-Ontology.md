## Brenda Tissue Ontology Network

The Brenda Tissue Ontology (BTO) is a monopartite network containing `Tissue` nodes and `HAS_PARENT` ontology edges. This network forms a Directed Acyclic Graph (DAG). The nodes and edges are extracted from [BTO OWL data](https://raw.githubusercontent.com/BRENDA-Enzymes/BTO/master/bto.owl).

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/667d4439-a5f9-4811-8ef2-1a1a6bc731b6">
</p>

A bipartite network can be formed with `SRA` nodes and associated `Tissue` nodes via `HAS_TISSUE_METADATA` edges. These edges are mined from BioSample metadata associated to the run which is then mapped to a matching term in the BTO.

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/aeb4cfc0-86db-47cd-bbd5-7e736f47dcb8">
</p>

## Summary stats

Total number of `Tissue` nodes: **6,569**

Total number of `HAS_PARENT` relationships: **15,292**

Total number of `HAS_TISSUE_METADATA` relationships: **6,869,797**

In the monopartite tissue network, the majority of the tissue nodes (6511/6569) form a connected component and the remaining 58 tissues are isolated.

## Community detection

Visualizing the entire network with a force-directed layout shows naturally forming communities of closely related tissue terms. We can use hierarchical community detection to reduce the number of labels during feature engineering, from 6569 intial terms to communities 1623 at the first level of hierarchical clustering. 

<p align="center">
<img width="700" src="https://github.com/user-attachments/assets/eab46cb8-8f3d-4538-8996-8f8f55dbd3e9">
</p>

