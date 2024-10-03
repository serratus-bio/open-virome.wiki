#### Overview

The Brenda Tissue Ontology (BTO) is a monopartite network containing `Tissue` nodes and `HAS_PARENT` ontology edges. This network forms a Directed Acyclic Graph (DAG). The nodes and edges are extracted from [BTO OWL data](https://raw.githubusercontent.com/BRENDA-Enzymes/BTO/master/bto.owl).

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/667d4439-a5f9-4811-8ef2-1a1a6bc731b6">
</p>

A bipartite network can be formed with `SRA` nodes and associated `Tissue` nodes via `HAS_TISSUE_METADATA` edges. These edges are mined from BioSample metadata associated to the run which is then mapped to a matching term in the BTO.

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/aeb4cfc0-86db-47cd-bbd5-7e736f47dcb8">
</p>

#### Network visualization

[placeholder]

#### Summary stats

Total number of `Tissue` nodes: **6,569**

Total number of `HAS_PARENT` relationships: **15,292**

Total number of `HAS_TISSUE_METADATA` relationships: **6,869,797**

In the monopartite tissue network, the majority of the tissue nodes (6511/6569) form a connected component and the remaining 58 tissues are isolated.

<p align="center">
<img width="700" src="https://github.com/user-attachments/assets/c9bb40e1-f54e-4886-a6a7-3a297f250164">
</p>

