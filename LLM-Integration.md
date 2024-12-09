> [!WARNING]  
> This feature and its documentation is still under development and may contain incorrect information. Please report any issues you run into on our [github page](https://github.com/serratus-bio/open-virome/issues/new/choose)

## Responsible AI

### Safety

By developing safety mechanisms early while LLM capabilities continue growing, we can establish safeguards for general applications of LLM research assistants in biological sciences.

The initial safety mechanisms in place are [content filters](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/content-filter) to annotate and block harmful inputs and outputs to the LLM, with high sensitivity on user inputs and medium sensitivity for generated outputs.


[Biosaftey levels](https://www.biosafety.be/content/tools-belgian-classification-micro-organisms-based-their-biological-risks) can be included in our knowledge graph to allow varying sensitivity for high-risk entities that may produce information hazards.

### Groundedness detection

The primary function of a RAG system is to constrain a pretrained LLM to a given knowledge base. Along with including grounding instructions in a prompt, we apply a [groundedness detection](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/groundedness) content filter policy to annotate and block LLM responses that do not refer to documents provided from our SRA-virus knowledge base.

### Security

Bot detection

WAF

Rate limits

## Applications

### GraphRAG global search

[placeholder]

### Module summarization

[placeholder]

### MWAS hypothesis generation

[placeholder]

### Local Chat

[placeholder]

## LLM configurations

### Models used

[placeholder]