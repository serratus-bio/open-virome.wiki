### RAG Review

Retrieval-augmented generation (RAG) is an approach to augment LLM generated text using data retrieved from a knowledge base to provide specialized responses and prevent hallucinations.
Initial approaches to RAG systems relied on vector embeddings to encode and search for documents most relevant to a user's query.
This approach is fast, but a substantial amount of relational and structural content is lost when documents are reduced to vector representations.
To mitigate this, GraphRAG encodes documents into graph structures which can be clustered into communities and summarized with an LLM.
At query time, community summaries are used to produce intermediate answers to a user's prompt.
Intermediate answers are then ranked and aggregated into a final global response, which was shown to outperform naive RAG systems in the examined benchmarks.
Although more computationally expensive, the GraphRAG algorithm follows a MapReduce pattern and can take advantage of parallelized calls to lightweight distilled LLMs (like gpt4o-mini).


For a more detailed overview of GraphRAG, you can refer to [Microsoft's release notes](https://microsoft.github.io/graphrag/) and this popular [Medium blog](https://medium.com/@zilliz_learn/graphrag-explained-enhancing-rag-with-knowledge-graphs-3312065f99e1).

<p align="center">
<img width="800" src="https://github.com/user-attachments/assets/02339e05-5f9d-49d7-9963-815486d148a0"/>
</p>
<p align="right">
<a href="https://arxiv.org/pdf/2404.16130">(img source)</a>
</p>



### Ontology ETL


The Open Virome GraphRAG system makes some modifications to the original indexing and extraction steps that take advantage of properties in our data. 
Our knowledge graph was constructed using various well-maintained ontologies (i.e. [NCBI Taxonomy](https://github.com/serratus-bio/open-virome/wiki/Taxonomy-Network), [sOTU Phylogeny](https://github.com/serratus-bio/open-virome/wiki/Phylogenetic-Network), [Brenda Tissue Ontology](https://github.com/serratus-bio/open-virome/wiki/Tissue-Network), [Human Disease Ontology](https://github.com/serratus-bio/open-virome/wiki/Disease-Network)). Instead of using an LLM to identify entities and relationships, we use curated biological ontologies to extract entities and relationships which form the "principal components" of our virome networks. 

<p align="center">
<img width="1000" src="https://github.com/user-attachments/assets/f8c631b2-f1d9-4bd5-a0ec-e45e2b78a981" />
</p>


This approach reduces the number of false positives that may be produced by an LLM and also provides a strategy for [entity resolution](https://neo4j.com/developer-blog/global-graphrag-neo4j-langchain/#Entity%20Resolution) since the ontology includes synonym mappings for entities and entity-entity similarity relationships which is used in the community clustering process.

<p align="center">
<img width="1000" src="https://github.com/user-attachments/assets/c7d95b47-e2a0-4c02-b9ea-8e2172178c2e" />
</p>


### Grounding with sequence data

Aside from relying only on user submitted metadata, we use sequence data to detect viruses with palmscan and detect other organisms with STAT. Additionally, instead of using an LLM to generate claims and covariates as is done in the original GraphRAG paper, we use [MWAS](https://github.com/declanlim/mwas/) to identify statistically significant associations between viral palmprint reads and metadata terms, which are used to provide supporting evidence to generated responses.


### Virome clustering

We use the [weighted Leiden algorithm](https://neo4j.com/docs/graph-data-science/current/algorithms/leiden/) on the full heterogeneous network to create communities.
The Leiden algorithm provides parameters that can be used to control the number of resulting clusters and their size distributions.
This introduces a trade off between speed and accuracy, since having more communities with smaller sizes would conserve more details but will take longer to query.
Conversely, having fewer clusters will be faster to query but causes information loss in outliers during the summarization process.
Overall, the clustering process and the summarization prompts are the main contributor to performance (both latency and accuracy).

### Virome LLM summarizations

Clusters are summarized using bioproject titles and descriptions as well as counts of top occuring metadata (Host label, STAT organisms, Tissues, Diseases, Sex, Biome, Country). In the future, the prompts we develop to summarize figures can be used to improve cluster summarizations to feedback into an improved GraphRAG system.


### Evaluations

[placeholder]

- Retrievals: benchmark with various types of questions and expected top k filters using Precision@k, Recall@k, MAP@k
- Grounding: detect hallucinated filters, invalid filters, inaccurate filters (compare to all possible valid vs actual)
- Safety: benchmark of extreme to medium risk biology and virus related questions


### Future research

- **GNN Clustering**: We can train a GNN to learn more specific virus embeddings and KNN clusters for viromes. sOTUs are assigned features using the metadata ontologies that they are associated with in the SRA dataset. The GNN uses these features to predict sOTU co-occurrence relationships in a semi-supervised link prediction task.

<p align="center">
<img width="1000"src="https://github.com/user-attachments/assets/0c43308e-de42-45da-84d0-6beb4b754e1c" />
</p>


- **STAT GraphRAG**: It's possible to expand this architecture to include the entire SRA (not just the runs with viruses) and use STAT organisms + Metadata as the edges that are clustered on. Removing PalmDB edges and context would make the responses less steered toward virus related responses, though we can still use palmprints and STAT organisms for safety-related checks. MWAS results could be computed using kmer abundance instead of using palmprint reads. Some consideration would be needed for selecting a taxonomic rank and kmer threshold to use for STAT, otherwise storing the graph and the computed number of clusters may become intractable. [Fast GraphRAG](https://github.com/circlemind-ai/fast-graphrag) may resolve some of these issues.
