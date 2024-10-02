#### Overview

The NCBI Taxonomy tree is a Monopartite network containing `Taxon` nodes, and `HAS_PARENT` ontology edges. This network has a hierarchical or tree structure. 

A bipartite network can be formed with `SRA` nodes associated `Taxon` nodes via `HAS_HOST_METADATA` edges.

A bipartite network can be formed with `SRA` nodes associated `Taxon` nodes via `HAS_HOST_STAT` edges.

A bipartite network can be formed with `SOTU` nodes associated `Taxon` nodes via `HAS_INFERRED_TAXON` edges.

#### Data sources
  
[NCBI taxdump FTP](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump/taxdump_readme.txt)

#### Schema

[placeholder]

#### Network visualization

[placeholder]

#### Summary stats

Total number of `Taxon` nodes: 2,501,873

Total number of `HAS_PARENT` relationships: 5,003,746

Total number of `HAS_HOST_METADATA` relationships: 7,679,352

Total number of `HAS_HOST_STAT` relationships: 17,597,641

Total number of `HAS_INFERRED_TAXON` relationships: 950,482

In the monopartite taxonomy network, all `Taxon` nodes form a single connected component.
