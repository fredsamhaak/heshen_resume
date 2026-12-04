# Role Action Plan 3: AIDD / Computational Drug Discovery

This file records the third role-specific action plan created from the 0522 FTJ JD review and the candidate's current CV.

## Plan 3: AIDD / Computational Drug Discovery

This is the stretch track. The candidate has adjacent evidence: neoantigen pipeline, MHC/antigen presentation modeling, antibody developability, biomarker/target discovery, DREAM drug perturbation modeling, and biomedical ML. But many AIDD roles in the JD are asking for deeper proof in molecular representation, ADMET, virtual screening, molecular generation, protein/antibody/siRNA design, and CADD tooling.

The goal is to make the candidate competitive for applied AIDD / computational drug-discovery data scientist roles first, not pure senior algorithm-research roles.

## Target Role

AIDD data scientist, computational drug discovery scientist, AI-for-drug-discovery engineer, target/biomarker discovery computational scientist, immuno-oncology computational scientist.

## Core JD Demands

The jobs ask for:

- ADMET / drug-likeness / molecular property prediction.
- Virtual screening and molecular prioritization.
- Molecular representations: SMILES, SELFIES, molecular graph, 3D conformer.
- RDKit, docking, possibly GROMACS/AutoDock/Rosetta.
- GNN, Transformer, diffusion/generative models.
- Protein/antibody/peptide/RNA sequence modeling.
- Target discovery and biomarker discovery from omics.
- High-quality model evaluation: generalization, interpretability, efficiency.
- Cross-functional work with biology, medicinal chemistry, pharmacology, and wet-lab teams.

## Current Fit

The candidate has partial but useful fit:

- Neoantigen pipeline from WES/RNA-seq through MHC binding and prioritization.
- MHC-I/MHC-II antigen presentation model reproduction.
- Antibody developability feature calculation.
- Fibrosis target/gene discovery from transcriptomics.
- DREAM drug perturbation prediction win.
- Multi-omics biomarker discovery.
- ML/deep-learning background.

## Main Gaps

The weak points are clear:

- No explicit RDKit / cheminformatics portfolio.
- No public ADMET benchmark.
- No demonstrated molecular graph or SMILES modeling.
- No docking/virtual screening artifact.
- No strong evidence for diffusion/generative molecular design.
- Limited proof of protein/antibody structure modeling beyond exposure.
- Not enough model validation under realistic split evidence.

## Priority Action Plan

1. Choose the correct AIDD sub-positioning.

   Do not position as a full-stack "molecular generation / diffusion model / CADD expert" yet.

   Best near-term positioning:

   > Computational biologist with AIDD-relevant experience in neoantigen prioritization, antibody developability, biomarker/target discovery, and applied molecular ML.

   Stronger niche:

   > Immuno-oncology / biologics-leaning AIDD candidate.

   This matches the CV better than generic small-molecule AIDD.

2. Build one ADMET / molecular property benchmark.

   Use MoleculeNet or Therapeutics Data Commons.

   Minimum requirements:

   - RDKit feature generation.
   - Morgan fingerprints.
   - Baseline models: logistic regression / random forest / XGBoost.
   - One neural model: MLP or simple GNN.
   - Proper split: scaffold split, not random-only.
   - Metrics: AUROC/AUPRC/RMSE depending on task.
   - Error analysis and applicability domain.
   - Markdown report explaining why scaffold split matters.

   Acceptance bar:

   > The candidate can discuss molecular ML evaluation without sounding like a generic ML person.

3. Build one virtual screening mini-pipeline.

   Keep it modest but real.

   Suggested project:

   - choose one target with public structure and known ligands
   - prepare ligand library
   - calculate RDKit descriptors and filters
   - run similarity search or docking if feasible
   - rank candidates
   - explain limitations

   Tools can include RDKit and AutoDock Vina if manageable.

   Acceptance bar:

   > The candidate can explain virtual screening workflow, input/output, false positives, and why docking scores are not truth.

4. Turn existing neoantigen experience into a defensible case study.

   This is his most natural AIDD bridge.

   Create a sanitized workflow diagram and technical note:

   - WES variant calling/filtering
   - RNA expression support
   - HLA/MHC typing
   - peptide generation
   - MHC-I/MHC-II binding prediction
   - expression/sequence filters
   - prioritization table
   - wet-lab validation handoff
   - limitations

   Acceptance bar:

   > The candidate can defend why this is drug-discovery relevant and where computational prediction can fail.

5. Build an antibody developability notebook.

   Use public antibody sequence data if possible.

   Include:

   - CDR length
   - hydrophobicity
   - charge
   - liabilities or simple developability flags
   - optional embedding from ESM/AntiBERTy if feasible
   - candidate ranking table
   - biological caveats

   Acceptance bar:

   > The candidate can credibly apply to antibody/biologics AI roles without pretending to be a structural antibody-design expert.

6. Learn the required AIDD vocabulary deeply.

   Prepare a written playbook covering:

   - ADMET vs activity vs toxicity
   - ligand-based vs structure-based screening
   - QSAR failure modes
   - scaffold split vs random split
   - docking score limitations
   - SMILES vs SELFIES vs molecular graph vs 3D conformer
   - GNN vs Transformer in molecular modeling
   - why molecular generation is hard to validate
   - antibody developability vs binding affinity
   - immunogenicity prediction limitations

   Acceptance bar:

   > The candidate can survive recruiter and technical screens without being exposed as "bioinformatics-only."

7. Add one target / biomarker discovery case.

   Use transcriptomics or single-cell data.

   Deliverables:

   - disease vs control DE analysis
   - pathway enrichment
   - cell-type-specific expression if single-cell
   - druggability / target-prioritization table
   - public database cross-check, such as Open Targets, DrugBank, ChEMBL, or literature
   - caveats

   Acceptance bar:

   > The candidate can connect omics analysis to target discovery, not just differential expression.

8. Add model interpretability and uncertainty.

   For the ADMET or molecular property project, include:

   - feature importance or SHAP for baseline model
   - calibration or uncertainty estimate if classification
   - examples of false positives/false negatives
   - discussion of dataset bias

   This is valuable because JDs mention interpretability and generalization.

9. Rewrite the AIDD CV after artifacts exist.

   Add only after real work exists:

   - "Built RDKit-based ADMET benchmark with scaffold split."
   - "Implemented molecular property prediction baselines and GNN/MLP comparison."
   - "Built virtual screening mini-pipeline with descriptor filtering and candidate ranking."
   - "Created neoantigen prioritization case study from WES/RNA-seq to MHC binding and expression filters."
   - "Built antibody developability analysis notebook using CDR/charge/hydrophobicity features."

10. Avoid the wrong jobs until proof exists.

   Do not prioritize roles demanding:

   - PhD-level molecular generation research.
   - diffusion/flow model development for molecules.
   - AlphaFold fine-tuning or protein-structure algorithm development.
   - deep medicinal chemistry ownership.
   - production AIDD platform leadership.

   Apply to those only after portfolio depth improves.

## Suggested Timeline

- Week 1: learn RDKit basics, SMILES, descriptors, fingerprints, scaffold split.
- Week 2: finish ADMET / molecular property benchmark.
- Week 3: write model evaluation report and error analysis.
- Week 4: build virtual screening mini-pipeline.
- Week 5: write neoantigen prioritization case study.
- Week 6: build antibody developability notebook.
- Week 7: build target/biomarker discovery case.
- Week 8: polish README files, diagrams, CV, and interview stories.

## Interview Readiness Questions

The candidate must be able to answer:

- Why scaffold split instead of random split?
- What makes ADMET prediction hard?
- What does RDKit give you and what does it not give you?
- What are the limits of docking scores?
- What is the difference between molecular activity and drug-likeness?
- How would you prioritize neoantigens computationally?
- How would you evaluate antibody developability?
- What biological validation is needed after computational screening?
- What AIDD areas are you not yet strong in?
- Why are you a credible AIDD candidate despite coming from bioinformatics?

## Competitiveness Bar

After this plan, the candidate can credibly say:

> I am not a pure medicinal chemist or foundation-model researcher, but I can build and evaluate applied computational drug-discovery workflows, especially around omics-driven target discovery, neoantigen prioritization, antibody developability, and molecular property modeling.

That is a believable and competitive AIDD bridge position.

