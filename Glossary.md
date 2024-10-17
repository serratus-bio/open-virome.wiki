Open Virome Project-specific terms:

## C
- Contig (Alex): ...

## E

- Experiment (context SRA, up for grabs): ...

## H
- Hit: Hit is almost never an appropriate choice as least ambiguous terms exist in the glossary. If that is not the case, feel free to add a new (term, definition) here.

## L
- Library: A sequencing library, usually alludes to one particular vial(?) coming from a biological sample that has been prepared to be sequenced. Avoid using **library** to refer to an **experiment** or a **run**; use the most appropriate term instead.

- Location: A point in space, particularly, in the globe (we use [WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System#WGS84)). While this definition may seem self-evident, it's important to state that this is the term that should be used over others (e.g. **place**, **site**, **spot**) which have a different meaning in the context of this project.

## P

- Palmprint (Alex): ...

## R
- Run (Alex): ...

## S
- sOTU: **s**pecies-like **O**perational **T**axonomic **U**nit, inferred from clustering all **palmprint**s in groups of sequences with >90% identity. A single **sOTU** is chosen as representative for each of these groups. An **sOTU** is a **palmprint** as well.

- Spot (Artem?): (slightly different meaning on STAT?)

- SRA: NCBI's **S**equence **R**ead **A**rchive, see [https://www.ncbi.nlm.nih.gov/sra/docs/](https://www.ncbi.nlm.nih.gov/sra/docs/).

## V

- [`Virome`](https://github.com/serratus-bio/open-virome/wiki/Virome): The collection of all viruses associated with a set of sequencing `runs`. Can also be denoted with single-curly brackets as `{Virome}` or to state a specific virome like that of Eimeria species, `{Eimeria}`.
