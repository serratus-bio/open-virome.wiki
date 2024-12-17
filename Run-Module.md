The SRA Run module encapsulates mandatory metadata fields associated with the SRA Run and BioProject. Optional metadata included with SRA BioSamples are presented in other modules. 

## Run Label

This is the "organism" label provided by the submitter. Although it is listed as organism, it can include any label that maps to a tax_id in [the NCBI Taxonomy](https://github.com/serratus-bio/open-virome/wiki/Taxonomy-Network). Since it's assigned by users and not validated, it's generally not reliable. Using sOTU Palmprints or STAT organisms will be more reliable whenever possible.

Plots include a `Target set` and `Control set` in horizontal bar plots with the ability to scroll. The `Target set` includes samples that match the user's query AND contain viruses. The `Control set` are any samples that were in BioProjects that match the user's query and are not included in the `Target set`.

Plots can display run count (number of samples), [Giga base pairs](https://www.metagenomics.wiki/pdf/qc/gbp), or percentage of total within the Target or Control set.

##  Run Technology

This is the assay type used for sequencing provided by the submitter. 

Plots can display run count (number of samples), [Giga base pairs](https://www.metagenomics.wiki/pdf/qc/gbp), or percentage of total within the Target or Control set.

## BioProject

This is the [SRA Bioproject](https://www.ncbi.nlm.nih.gov/bioproject/) which contains a set of Runs related to a given research project.

The plots show the distribution of sizes of BioProjects that match the user's query as well as distribution of the percentage of runs within each BioProject that match the target set (coverage). 