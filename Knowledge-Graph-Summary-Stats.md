## Monopartite networks

<details>
  <summary><h3>Phylogenetic network</h3></summary>
  
  More Details on the phylogenetic network can be found [in this wiki.](https://github.com/serratus-bio/open-virome/wiki/Phylogenetic-Network)

  #### Data sources
  
  This network consists of sOTU virus nodes and sequence similarity edges connecting them. sOTUs are from [palmdb](https://github.com/ababaian/palmdb) and sequence similarity edges are generated from [USEARCH](https://drive5.com/usearch/manual/uclust_algo.html).

  The graph uses a cutoff of 40% similarity:
  ```
  usearch -calc_distmx otu_centroids.fa -tabbedout palmdb.40id_edge.txt \
        -maxdist 0.6 -termdist 0.7
  ```

  #### Schema visualization
  [placeholder]

  #### Full network visualization

  [placeholder]

  #### Summary stats

  [placeholder]
</details>


<details>
  <summary><h3>NCBI taxonomy</h3></summary>
  
  #### Overview

  [placeholder]

  #### Schema visualization

  [placeholder]

  #### Full network visualization

  [placeholder]

  #### Summary stats

  [placeholder]
</details>

<details>
  <summary><h3>Brenda tissue ontology</h3></summary>
  
  #### Overview

  [placeholder]

  #### Schema visualization

  [placeholder]

  #### Full network visualization

  [placeholder]

  #### Summary stats

  [placeholder]
</details>

<details>
  <summary><h3>SRA experiments</h3></summary>
  
  #### Overview

  [placeholder]

  #### Schema visualization

  [placeholder]

  #### Full network visualization

  [placeholder]

  #### Summary stats

  [placeholder]
</details>


## Bipartite Edges


<details>
  <summary><h3>SRA-sOTU</h3></summary>
  
  #### Overview

  [placeholder]

  #### Summary stats

  [placeholder]
</details>

<details>
  <summary><h3>SRA-Host (Label)</h3></summary>
  
  #### Overview

  [placeholder]

  #### Summary stats

  [placeholder]
</details>



<details>
  <summary><h3>SRA-Host (STAT)</h3></summary>
  
  #### Overview

  [placeholder]

  #### Summary stats

  [placeholder]
</details>

<details>
  <summary><h3>SRA-Tissue</h3></summary>
  
  #### Overview

  [placeholder]

  #### Summary stats

  [placeholder]
</details>

<details>
  <summary><h3>sOTU-Taxonomy</h3></summary>
  
  #### Overview

  [placeholder]

  #### Summary stats

  [placeholder]
</details>



