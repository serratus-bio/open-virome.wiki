Open Virome project specific terms:

## C
- Contig: A **contig**uous representation of a genomic region, usually derived from assembling a bunch of smaller sequence segments that overlap to some extent. A **palmprint** can appear more than once in one particular **run** (after assembling), this could mean that multiple copies of the same viral sequence were present; **contig** is the organization level that allows them to be properly counted and differentiated from each other.

## E

- Experiment (under the context of SRA, someone?): ...

## H
- Hit: Hit is almost never an appropriate choice as least ambiguous terms exist in the glossary. If that is not the case, feel free to add a new (term, definition) here.

## L
- Library: A sequencing library, usually alludes to one particular vial(?) coming from a biological **sample** that has been prepared for sequencing. Avoid using **library** to refer to an **experiment** or a **run**; use the most appropriate term instead.

- Location: A point in space, particularly, in the globe (we use [WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System#WGS84)). While this definition may seem self-evident, it's important to state that this is the term that should be used over others (e.g. **place**, **site**, **spot**) which have a different meaning in the context of this project.

## P

- Palmprint: A protein sequence spanning three well-conserved sequence motifs (A, B and C) of an RdRP, including intervening variable regions. All *palmprint*s are unique, which makes them suitable to be used as a primitive for fingerprinting viruses.

## R
- Run: Data derived from sequencing a **library**. i.e. output from the sequencer. An **experiment** may contain more than one associated **run**s.

## S
- sOTU: **s**pecies-like **O**perational **T**axonomic **U**nit, inferred from clustering all **palmprint**s in groups of sequences with >90% identity. A single **sOTU** is chosen as representative for each of these groups. An **sOTU** is a **palmprint** as well.

- Spot (Artem?): (slightly different meaning on STAT?)

- SRA: NCBI's **S**equence **R**ead **A**rchive, see [https://www.ncbi.nlm.nih.gov/sra/docs/](https://www.ncbi.nlm.nih.gov/sra/docs/).

## V

- [`Virome`](https://github.com/serratus-bio/open-virome/wiki/Virome): The collection of all viruses associated with a set of sequencing `runs`. Can also be denoted with single-curly brackets as `{Virome}` or to state a specific virome like that of Eimeria species, `{Eimeria}`.
