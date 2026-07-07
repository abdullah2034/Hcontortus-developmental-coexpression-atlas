# H. contortus developmental co-expression atlas supplementary data

This repository contains supplementary data, processed outputs, intermediate checkpoints, figures, and analysis scripts associated with the manuscript:

**A stage-resolved gene co-expression atlas of the *Haemonchus contortus* life cycle integrated with a developmental proteome**

## Overview

This supplementary archive supports a stage-resolved transcriptomic and proteomic analysis of *Haemonchus contortus* development. Public RNA-seq data were curated across major life-cycle stages, quantified against the *H. contortus* reference transcriptome, normalized, and used to construct a weighted gene co-expression network. The resulting modules were analysed for developmental-stage association, hub genes, functional enrichment, transcriptome-proteome concordance, free-living to parasitic transition patterns, and orthology-guided protein-protein interaction networks.

## Repository contents

The repository includes the following types of files:

- **Sample metadata and QC files**  
  Curated RNA-seq sample sheets, mapping-rate summaries, sample-exclusion records, and batch/QC decision files.

- **Expression matrices**  
  Raw and processed count matrices, TPM matrix, effective-length matrix, and sample annotation tables.

- **WGCNA network outputs**  
  Module assignments, module eigengenes, module-trait correlations, module peak-stage mapping, hub-gene tables, and WGCNA checkpoint files.

- **Functional enrichment results**  
  GO and KEGG enrichment tables for co-expression modules, together with figure-ready enrichment data.

- **Proteome integration files**  
  Crosswalk files linking Haecon-5 proteome identifiers to ISE/WBPS19 transcriptome gene identifiers, mapped proteome tables, and transcriptome-proteome concordance outputs.

- **Free-living to parasitic transition analysis**  
  Differential-expression results comparing free-living and parasitic phases, including module-level transition bias summaries.

- **Protein-protein interaction network files**  
  Orthology-guided STRING network edges, node tables, topology summaries, and top network hub tables.

- **Supplementary figures**  
  Data-landscape, quantification QC, sample-correlation, soft-threshold, module-dendrogram, and RNA-seq availability figures.

- **Analysis scripts**  
  R scripts used for metadata construction, matrix merging, QC, WGCNA, module-stage analysis, hub-gene extraction, enrichment, proteome concordance, transition analysis, and module dendrogram generation.

- **Data checkpoints**  
  RDS checkpoint files for the WGCNA network, enrichment analysis, proteome concordance, and transition analysis.

## Key supplementary files

- `supplementary_index.tsv`  
  Annotated index of supplementary files.

- `sample_sheet_master.tsv`  
  Master RNA-seq sample metadata table.

- `sample_sheet_core.tsv` and `sample_sheet_final.tsv`  
  Curated developmental RNA-seq sample tables used for analysis.

- `counts_matrix.tsv` and `tpm_matrix.tsv`  
  Gene-level expression matrices.

- `module_assignments.tsv`  
  WGCNA module assignment for each network gene.

- `module_trait_correlations.tsv` and `module_trait_pvalues.tsv`  
  Module-stage association results.

- `hub_genes_per_module.tsv`  
  Candidate hub genes ranked by intramodular connectivity.

- `go_enrichment_per_module.tsv` and `kegg_enrichment_per_module.tsv`  
  Functional enrichment results.

- `concordance_per_stage.tsv`  
  Transcriptome-proteome concordance statistics by matched developmental stage.

- `transition_de_genes.tsv`  
  Genes associated with the free-living to parasitic transition.

- `ppi_nodes.tsv` and `ppi_edges.tsv`  
  Orthology-guided STRING network files.

## Raw data sources

The RNA-seq libraries analysed in this study are publicly available from the European Nucleotide Archive under the following study accessions:

- `PRJEB1360`
- `PRJNA663203`
- `PRJNA205196`

The developmental proteome atlas used for transcriptome-proteome integration is available from PRIDE under accession:

- `PXD066296`

## Reference annotation

Gene-level transcriptomic analyses use *H. contortus* ISE/WormBase ParaSite WBPS19 identifiers of the form:

`HCON_########`

The developmental proteome atlas was generated using the Haecon-5 assembly. Proteome identifiers were linked to WBPS19/ISE transcriptome gene identifiers using reciprocal-best-hit protein-sequence mapping.

## Notes on interpretation

The WGCNA modules represent co-expression structure and should not be interpreted as proof of direct gene regulation. Hub genes are computationally defined candidate hub genes based on network connectivity and require functional validation. Protein-protein interaction analyses are orthology-guided because direct *H. contortus* coverage in STRING was unavailable; therefore, PPI results should be interpreted as supportive comparative evidence rather than direct experimental interaction evidence in *H. contortus*.


## Contact

For questions about this supplementary dataset, please contact the corresponding author listed in the manuscript.
