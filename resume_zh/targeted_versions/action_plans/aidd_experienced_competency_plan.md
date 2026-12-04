# AIDD Experienced-Competency Plan

Source context:

- Candidate CV: `resume_zh/CV_HeShen_zh.md`
- AIDD JD extraction: `JD/aidd_core_competence_requirements.md`
- Existing AIDD action plan: `resume_zh/targeted_versions/action_plans/role_action_plan_3_aidd_computational_drug_discovery.md`

## Executive Judgment

The candidate cannot truthfully become a senior AIDD expert in a few days. That level usually requires years of drug-discovery cycles, failed models, assay feedback, chemistry/biology trade-offs, and cross-functional project experience.

The realistic goal is different:

> Build experienced-like competency evidence for an applied AIDD / computational biology / immuno-oncology / biologics-facing role, where the candidate can show that he understands drug-discovery decisions, not just AI demos.

The candidate should not compete head-on with senior medicinal chemistry, de novo molecule generation, protein foundation-model, or CADD platform experts. He should build a defensible niche around:

- Neoantigen prioritization.
- Antigen presentation and MHC binding modeling.
- Antibody developability.
- Omics-driven target and biomarker discovery.
- Molecular property modeling as an added credibility patch.
- Reproducible ML workflows and cross-functional delivery.

## What "Experienced" Means in AIDD

An experienced AIDD candidate is not defined by being able to build a model. With modern LLMs, that is too easy.

Experienced AIDD competence means the candidate can answer these questions under pressure:

1. What drug-discovery decision does this model support?
2. What assay, endpoint, species, unit, and data-generation context produced the labels?
3. Where can data leakage hide?
4. Why is this split strategy realistic?
5. What would make a computational hit biologically or chemically implausible?
6. What should the wet-lab team test next?
7. How would new experimental results update the model or prioritization?
8. What are the limitations, and what should not be claimed?

## Competency Pillars to Build

| Pillar | What he must prove | Evidence artifact |
|---|---|---|
| Drug-discovery decision framing | Can translate a biological or medicinal problem into a modelable decision. | One-page decision memo for each project. |
| Data and assay literacy | Understands labels, noise, duplicate conflicts, assay context, and endpoint limitations. | Data audit section in every project README. |
| Molecular and sequence representation | Understands when to use fingerprints, descriptors, graphs, structures, protein/RNA/antibody sequences, or embeddings. | Representation comparison table. |
| Validation and leakage control | Can explain random split, scaffold split, temporal split, external validation, calibration, and applicability domain. | Validation report with failure examples. |
| Biological/chemical plausibility | Can judge if model output makes sense for target, molecule, sequence, developability, or wet-lab feasibility. | Prioritized candidate table with caveats. |
| Closed-loop thinking | Can define the next experiment, how results return, and how the model changes. | Design-Make-Test-Analyze handoff plan. |
| Communication | Can explain to biologists, chemists, ML engineers, and hiring managers without exaggeration. | Interview story bank and polished CV bullets. |

## Plan A: 5-Day Interview Survival Sprint

Use this if interviews may happen immediately. The purpose is not deep mastery; it is to prevent shallow or wrong answers.

### Day 1: Positioning and Gap Lock

Deliverables:

- AIDD positioning statement:

  > Applied computational biology / AIDD candidate focused on immuno-oncology, neoantigen prioritization, antibody developability, biomarker discovery, and reproducible ML workflows.

- One-page "not claiming" list:
  - Not claiming senior medicinal chemistry expertise.
  - Not claiming production CADD platform ownership.
  - Not claiming diffusion-model or foundation-model research experience.
  - Not claiming direct wet-lab execution.

- Ten interview-ready project anchors from the CV:
  - Neoantigen pipeline.
  - MHC-I/MHC-II antigen presentation model.
  - Antibody developability calculation.
  - DREAM drug perturbation prediction.
  - Multi-omics biomarker mining.
  - Fibrosis target discovery.
  - DOE + ML culture-medium optimization.
  - Clinical risk prediction workflow at Sanofi.
  - scRNA-seq workflow ownership.
  - Omicverse LLM-assisted annotation contribution.

### Day 2: AIDD Concept Drill

He must be able to explain, from memory:

- ADMET versus activity versus toxicity.
- Hit identification versus lead optimization.
- Ligand-based versus structure-based screening.
- QSAR and why it fails.
- Scaffold split and why random split overstates performance.
- Applicability domain and uncertainty.
- Docking score limitations.
- Molecular fingerprints versus graphs versus 3D conformers.
- Antibody affinity versus developability.
- Neoantigen binding versus presentation versus immunogenicity.

Acceptance bar:

- He can give a 2-minute answer and a 30-second answer for each topic.
- Every answer includes one limitation or failure mode.

### Day 3: Expert-Style ADMET Mini-Project Design

Do not just build an RDKit notebook. Write the design first.

Required sections:

- Drug-discovery decision: "prioritize molecules for follow-up ADMET risk review."
- Dataset and endpoint: source, assay type, units, duplicates, missing values.
- Molecule standardization: salts, invalid SMILES, duplicates, stereochemistry caveats.
- Representation: Morgan fingerprints plus RDKit descriptors as baseline.
- Split: scaffold split as main result, random split only as leakage contrast.
- Metrics: AUROC/AUPRC for classification or RMSE/MAE for regression.
- Error analysis: top false positives and false negatives.
- Applicability domain: where predictions should not be trusted.
- Next experiment: what chemistry/ADME assay should verify.

Acceptance bar:

- A hiring manager can see that he knows how ADMET models are misused.

### Day 4: CV and Interview Story Rewrite

Rewrite AIDD-facing bullets around decisions, not tools:

- Bad: "Used machine learning for drug discovery."
- Better: "Built prioritization workflow linking WES/RNA-seq evidence, MHC binding prediction, expression support, and peptide filtering to select neoantigen candidates for downstream validation."

Prepare five STAR stories:

1. From biological question to computational workflow.
2. From messy biomedical data to model-ready dataset.
3. From model performance to decision support.
4. From model failure or limitation to next iteration.
5. From cross-functional disagreement to aligned project plan.

### Day 5: Mock Technical Screen

Run a hard mock interview covering:

- "Why are you credible for AIDD?"
- "What is your weakest AIDD area?"
- "Why is scaffold split important?"
- "How would you evaluate an ADMET model?"
- "How would you prioritize neoantigens?"
- "How would you assess antibody developability?"
- "How would you work with medicinal chemists?"
- "What would you test next in the lab?"

Acceptance bar:

- He gives direct, specific answers.
- He admits gaps without surrendering the whole role.
- He connects every answer to a drug-discovery decision.

## Plan B: 30-Day Credible Practitioner Plan

Use this to become genuinely stronger, not just interview-polished.

### Week 1: ADMET / Molecular Property Decision Project

Build one complete project, but judge it by expert criteria.

Deliverables:

- Reproducible repo or folder.
- Dataset audit.
- Molecule standardization report.
- RDKit descriptor and Morgan fingerprint baselines.
- Scaffold split and random split comparison.
- Calibration or uncertainty section.
- Error analysis with molecule examples.
- Decision memo: "Would I recommend these compounds for follow-up? Why?"

Acceptance bar:

- He can explain why model accuracy is not enough.
- He can identify data leakage, endpoint ambiguity, and out-of-domain molecules.

### Week 2: Neoantigen Prioritization Case Study

Turn the existing strongest CV evidence into an AIDD-quality case.

Deliverables:

- Workflow diagram:
  - WES variant detection.
  - RNA expression support.
  - HLA/MHC typing.
  - Mutant peptide generation.
  - MHC-I/MHC-II binding prediction.
  - Expression and sequence filters.
  - Candidate prioritization.
  - Wet-lab handoff.

- Written caveats:
  - Binding is not presentation.
  - Presentation is not immunogenicity.
  - Tumor heterogeneity and expression matter.
  - HLA typing and variant calling errors propagate.

Acceptance bar:

- He can defend why this is a drug-discovery workflow, not just bioinformatics.

### Week 3: Antibody / Biologics Developability Project

Build a public or sanitized notebook around antibody sequence developability.

Deliverables:

- CDR length, charge, hydrophobicity, simple liability flags.
- Candidate ranking table.
- Optional protein language model embedding comparison if feasible.
- Explanation of developability versus binding affinity.
- Proposed experimental checks:
  - Expression.
  - Aggregation.
  - Stability.
  - Specificity.
  - Immunogenicity risk.

Acceptance bar:

- He can credibly speak to biologics-facing AIDD roles without pretending to be a structural antibody-design expert.

### Week 4: Target / Biomarker Discovery Decision Case

Use transcriptomics or single-cell data to build a target-prioritization workflow.

Deliverables:

- Differential expression or cell-type-specific signal.
- Pathway enrichment.
- Disease relevance.
- Druggability or tractability check.
- Public database/literature cross-check.
- Prioritized target table with reasons and caveats.

Acceptance bar:

- He can explain how target discovery differs from finding differentially expressed genes.

## Plan C: 90-Day Experienced-Like Niche Plan

This is the plan that can genuinely move him closer to experienced AIDD competence.

### Month 1: Build Three High-Quality Case Studies

Required artifacts:

1. ADMET / molecular property modeling with scaffold split and decision memo.
2. Neoantigen prioritization case with wet-lab handoff logic.
3. Antibody developability case with sequence-feature ranking and caveats.

Each case must include:

- Data source and endpoint definition.
- Modeling or scoring method.
- Validation strategy.
- Failure modes.
- Decision output.
- Next experiment.

### Month 2: Add Closed-Loop and Agentic Workflow Layer

Build one lightweight LLM/Agent workflow that does not overclaim.

Recommended project:

> A drug-discovery decision-support agent that reads a target or candidate list, retrieves structured evidence, calls local scoring scripts, produces a prioritized table, and writes a caveated report.

It should call tools rather than hallucinate:

- RDKit scoring script.
- Literature or local evidence extraction.
- Public database lookup if available.
- Ranking and caveat generator.

Acceptance bar:

- The agent is an orchestrator, not the source of truth.
- Outputs are traceable to tools/data.
- The report states uncertainty and next experiment.

### Month 3: Simulate an Experienced AIDD Project Review

Create a final portfolio report:

- "What I would build first in an AIDD team."
- "What data I would request from wet lab / chemistry."
- "How I would prioritize candidates."
- "How I would avoid false confidence."
- "How I would decide whether the model is useful."
- "How I would iterate after new assay results."

Run three mock reviews:

1. ML engineer review: model, split, metrics, leakage.
2. Biologist review: mechanism, assay relevance, wet-lab validation.
3. Medicinal chemistry/CADD review: molecule quality, liabilities, synthesizability, docking limits.

Acceptance bar:

- He can defend decisions under cross-functional questioning.

## Evidence Portfolio Checklist

Before calling him AIDD-ready, require these files or equivalents:

- `aidd_positioning_statement.md`
- `aidd_interview_story_bank.md`
- `admet_benchmark/README.md`
- `admet_benchmark/data_audit.md`
- `admet_benchmark/validation_report.md`
- `neoantigen_prioritization_case_study.md`
- `antibody_developability_case_study.md`
- `target_biomarker_discovery_case_study.md`
- `aidd_cv_bullets.md`
- `aidd_mock_interview_qna.md`

## What To Stop Doing

- Do not spend most of the time watching general AIDD courses.
- Do not build many shallow notebooks.
- Do not claim "experienced AIDD expert" on the CV.
- Do not lead with generic LLM/Agent language.
- Do not chase diffusion/generative molecule models before he can explain ADMET, leakage, assay context, and experimental validation.
- Do not apply mainly to roles requiring senior medicinal chemistry or protein foundation-model research.

## Best-Fit Job Targets After This Plan

Prioritize:

- AIDD data scientist.
- Computational drug discovery scientist, applied track.
- Immuno-oncology computational scientist.
- Neoantigen / antigen presentation bioinformatics scientist.
- Antibody developability / biologics data scientist.
- Omics-driven target discovery scientist.
- Biomedical AI workflow / Agent engineer for R&D teams.

Avoid as primary targets:

- Senior medicinal chemistry CADD lead.
- De novo molecular generation research scientist.
- Protein foundation-model scientist.
- AlphaFold/model architecture research roles.
- Production AIDD platform lead.

## Final Competency Bar

He is ready to interview for AIDD-adjacent roles when he can truthfully say:

> I can build and evaluate applied computational drug-discovery workflows, especially around immuno-oncology, neoantigen prioritization, antibody developability, omics-driven target discovery, and molecular property modeling. I understand that AIDD value is not model accuracy alone; it is whether the model improves a real Design-Make-Test-Analyze decision and produces a biologically testable next step.

That is the correct target. It is honest, strong, and much harder to fake than an RDKit demo.
