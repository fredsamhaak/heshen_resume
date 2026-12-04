# Role Action Plan 1: Single-Cell / Multi-Omics Bioinformatics

This file records the first role-specific action plan created from the 0522 FTJ JD review and the candidate's current CV.

## Plan 1: Single-Cell / Multi-Omics Bioinformatics

This is the candidate's strongest and most realistic primary track. The goal is to make him look not like "someone who has used Scanpy," but like a person who can own messy omics projects end to end and defend every analytical decision.

## Target Role

Single-cell / multi-omics bioinformatics scientist or computational biologist.

## Core JD Demands

- RNA-seq, scRNA-seq, spatial transcriptomics, WES/WGS, metagenomics or microbiome analysis.
- Independent analysis planning, pipeline execution, result interpretation, and reporting.
- Target discovery and biomarker discovery.
- Python and R.
- Linux/HPC.
- Workflow tools: Snakemake or Nextflow.
- Biological interpretation, not just plotting.
- Clear communication with wet-lab, clinical, or project teams.

## Current Fit

The candidate is already credible here because the CV has:

- scRNA-seq pipeline construction and upgrade.
- scRNA-seq tertiary analysis: QC, clustering, annotation, DE, pseudotime, cell communication, TF analysis, BCR/TCR.
- bulk RNA-seq, WES, neoantigen, microbiome, biomarker and multi-omics experience.
- DREAM Challenge external modeling proof.
- Wet-lab/client-facing communication experience.

## Main Gaps

The current weakness is not lack of experience. It is lack of public, inspectable proof.

The candidate needs:

- One flagship reproducible single-cell project.
- One workflow-engineered pipeline using Snakemake or Nextflow.
- Stronger spatial transcriptomics exposure.
- Clearer examples of biological conclusions.
- Better interview defense for QC, batch correction, annotation, doublets, and invalid analysis choices.

## Priority Action Plan

1. Build one flagship single-cell case study.

   Choose one public dataset that is messy enough to be credible: cancer, immune disease, fibrosis, COVID BALF, tumor microenvironment, or PBMC perturbation.

   Deliverables:

   - GitHub repo.
   - `README.md` with biological question and analysis plan.
   - `environment.yml` or `pyproject.toml`.
   - Raw data source documentation.
   - Scripted analysis, not only notebook.
   - Final report in Markdown or HTML.
   - Figures: QC, UMAP, marker genes, annotation evidence, DE/pathway result.
   - "What looked wrong and how I fixed it" section.

   Acceptance bar:

   > A recruiter or hiring manager can open the repo and see that the candidate can run a real single-cell analysis from input to biological conclusion.

2. Make the analysis reproducible with Snakemake or Nextflow.

   Build a small workflow around the flagship project.

   Minimum pipeline stages:

   - download or register input data
   - QC metrics
   - filtering
   - normalization
   - dimensionality reduction
   - clustering
   - marker discovery
   - annotation table generation
   - report rendering

   Acceptance bar:

   > One command can rerun the core analysis and regenerate key outputs.

3. Create a single-cell decision playbook.

   Prepare a short technical note answering:

   - How do you choose QC thresholds?
   - How do you detect doublets?
   - When do you remove mitochondrial-high cells?
   - Harmony vs scVI vs no batch correction?
   - Marker-based vs reference-based annotation?
   - When is pseudotime invalid?
   - How do you avoid overinterpreting cell communication?
   - How do you validate a rare cluster?

   Acceptance bar:

   > The candidate can survive a hostile technical interview without sounding vague.

4. Add one spatial transcriptomics mini-project.

   Do not try to become a spatial expert overnight. Build enough evidence to show adjacency.

   Suggested scope:

   - Use a public Visium dataset.
   - Run basic QC, normalization, clustering.
   - Map marker genes spatially.
   - Use cell2location, Tangram, or a lighter reference-mapping method if feasible.
   - Compare spatial patterns with scRNA-seq-derived cell types.

   Acceptance bar:

   > The candidate can truthfully say: "I have hands-on spatial transcriptomics exposure and understand how it connects with scRNA-seq."

5. Add one bulk RNA-seq / biomarker mini-case.

   Since JDs mention target discovery and biomarker development, build a compact case.

   Deliverables:

   - DE analysis with PyDESeq2 or DESeq2.
   - Pathway enrichment.
   - Candidate biomarker/target prioritization table.
   - Biological interpretation and caveats.

   Acceptance bar:

   > The candidate can show he understands target/biomarker discovery beyond single-cell visualization.

6. Prepare five interview stories.

   Each story should use this structure:

   `problem -> data -> method -> key decision -> result -> limitation`

   Required stories:

   - A single-cell dataset that looked wrong.
   - A difficult cell annotation.
   - A batch effect decision.
   - A biomarker or target discovery example.
   - A project where communication with wet-lab/client changed the analysis.

7. Rewrite the CV again after the artifacts exist.

   Once the above artifacts are done, update the single-cell CV version with proof links:

   - GitHub project link.
   - Report link.
   - Workflow link.
   - "Reproducible scRNA-seq analysis pipeline using Snakemake/Nextflow."
   - "Spatial transcriptomics mini-project."
   - "Bulk RNA-seq biomarker case study."

   The CV becomes much stronger once claims point to artifacts.

## Suggested Timeline

- Week 1: choose dataset, define question, set up repo/environment.
- Week 2: finish core scRNA-seq analysis and report.
- Week 3: wrap it in Snakemake/Nextflow.
- Week 4: write decision playbook and interview stories.
- Week 5: spatial transcriptomics mini-project.
- Week 6: bulk RNA-seq biomarker mini-case.
- Week 7: polish GitHub, figures, README, and CV.
- Week 8: mock interviews and application push.

## Competitiveness Bar

After this plan, the candidate should be able to say:

> I can independently run and defend a reproducible single-cell/multi-omics analysis, from raw data and QC through annotation, biological interpretation, reporting, and stakeholder communication.

That is the core message for this track.

