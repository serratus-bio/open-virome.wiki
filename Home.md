### `{Virome}`

For *Open Virome* we define a `{Virome}` as the collection of all viruses _associated_ with a set of sequencing datasets (called `runs`). Any shared run-property can unify the set of runs into a virome, and runs can belong to multiple viromes, for example

(1) All runs which are labelled as `Eimeria sp.` make the `Eimeria Virome`

(2) All runs originating from `Lake Garibaldi` make the `Lake Garibaldi Virome`

(3) All runs taken from freshwater lakes make the `Freshwater Lake Virome`

### Virome Graph

The `{Virome}` can be represented as a `weighted`, `undirected`, `bipartite` graph where:

- Virus Node (hexagon): are virus `species-like Operational Taxonomic Units (sOTU)`, defined in (`palmDB`)[https://github.com/ababaian/palmdb]
- Run Node (circle): are sequencing `runs` of the`{Virome}`
- Edge (solid line): indicates the presence of the virus was detected within the run
- Edge (weight): is a relative quantification measuring the abundance the virus in the run. Currently set as the read-coverage of the virus contig.

![Virome Example](https://github.com/user-attachments/assets/3f824a68-89f7-4af6-aa0b-658d63364a82)


The displayed label on the Virome Graph will be the `taxonomic species` taken from the highest quality alignment of the `sOTU` (u26089) to GenBank (Eimeria stiedai RNA virus 1, `YP_009551684.1` aligned with 100% amino acid identity).

![image](https://github.com/user-attachments/assets/f7511802-d188-4cd7-a652-4235deade992)

