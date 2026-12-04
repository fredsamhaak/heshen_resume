# Role Action Plans: Single-Cell/Multi-Omics and Biomedical LLM/Agent

This file records the first two role-specific action plans created from the 0522 FTJ JD review and the candidate's current CV.

## Plan 1: Single-Cell / Multi-Omics Bioinformatics

This is the candidate's strongest and most realistic primary track. The goal is to make him look not like "someone who has used Scanpy," but like a person who can own messy omics projects end to end and defend every analytical decision.

### Target Role

Single-cell / multi-omics bioinformatics scientist or computational biologist.

### Core JD Demands

- RNA-seq, scRNA-seq, spatial transcriptomics, WES/WGS, metagenomics or microbiome analysis.
- Independent analysis planning, pipeline execution, result interpretation, and reporting.
- Target discovery and biomarker discovery.
- Python and R.
- Linux/HPC.
- Workflow tools: Snakemake or Nextflow.
- Biological interpretation, not just plotting.
- Clear communication with wet-lab, clinical, or project teams.

### Current Fit

The candidate is already credible here because the CV has:

- scRNA-seq pipeline construction and upgrade.
- scRNA-seq tertiary analysis: QC, clustering, annotation, DE, pseudotime, cell communication, TF analysis, BCR/TCR.
- bulk RNA-seq, WES, neoantigen, microbiome, biomarker and multi-omics experience.
- DREAM Challenge external modeling proof.
- Wet-lab/client-facing communication experience.

### Main Gaps

The current weakness is not lack of experience. It is lack of public, inspectable proof.

The candidate needs:

- One flagship reproducible single-cell project.
- One workflow-engineered pipeline using Snakemake or Nextflow.
- Stronger spatial transcriptomics exposure.
- Clearer examples of biological conclusions.
- Better interview defense for QC, batch correction, annotation, doublets, and invalid analysis choices.

### Priority Action Plan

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

### Suggested Timeline

- Week 1: choose dataset, define question, set up repo/environment.
- Week 2: finish core scRNA-seq analysis and report.
- Week 3: wrap it in Snakemake/Nextflow.
- Week 4: write decision playbook and interview stories.
- Week 5: spatial transcriptomics mini-project.
- Week 6: bulk RNA-seq biomarker mini-case.
- Week 7: polish GitHub, figures, README, and CV.
- Week 8: mock interviews and application push.

### Competitiveness Bar

After this plan, the candidate should be able to say:

> I can independently run and defend a reproducible single-cell/multi-omics analysis, from raw data and QC through annotation, biological interpretation, reporting, and stakeholder communication.

That is the core message for this track.

## Plan 2: Biomedical LLM / Agent Workflow

This is a growth track, not the candidate's strongest current track. The candidate has useful biological context and Python/data-analysis experience, but the JD standard is much higher: employers want evidence of working LLM systems, not "LLM interest."

The goal is to build enough proof that he can credibly say:

> I understand biomedical workflows deeply, and I can build LLM/Agent systems that automate parts of those workflows with evaluation, traceability, and guardrails.

### Target Role

Biomedical LLM engineer, AI+Bio workflow engineer, biomedical Agent engineer, medical/scientific automation engineer.

### Core JD Demands

The jobs in the PDF repeatedly ask for:

- LLM application development.
- Agentic AI systems for genomics, clinical trials, computational pathology, or cancer research.
- RAG systems and vector databases.
- Tool/function calling.
- REST APIs and system integration.
- Python engineering, SQL, Unix/Linux.
- Testing, CI/CD, version control.
- Evaluation frameworks for generated outputs.
- Safety guardrails, auditability, compliance, reproducibility.
- Ability to work with biomedical domain experts.
- Sometimes cloud, Docker, MLOps, FastAPI, vLLM/SGLang, LangChain/LangGraph/LlamaIndex/Pydantic-AI.

### Current Fit

The candidate has partial fit:

- Strong biomedical workflow understanding.
- scRNA-seq, neoantigen, clinical trial, antibody, multi-omics context.
- Python/data-analysis background.
- LLM exploration in bioinformatics workflows.
- Omicverse contribution around local LLM cell subtype annotation.
- Cross-functional communication experience.

### Main Gaps

The candidate is not yet competitive for strong LLM/Agent roles unless he adds proof of:

- A working Agent system.
- RAG implementation.
- Tool-calling.
- API deployment.
- Evaluation set and metrics.
- Traceable outputs.
- Tests and engineering hygiene.
- Clear statement of limitations.

### Priority Action Plan

1. Build one biomedical Agent demo.

   This is the most important artifact.

   Suggested project:

   > A single-cell interpretation assistant that reads analysis outputs, retrieves marker/literature evidence, calls Python tools, and generates an auditable cell-type annotation/report draft.

   It should not pretend to replace biological judgment. It should assist with:

   - cluster marker summarization
   - candidate cell-type suggestions
   - marker evidence retrieval
   - uncertainty flags
   - report drafting
   - citation/source logging
   - tool-call trace

   Acceptance bar:

   > The project proves the candidate can build a real biomedical LLM workflow, not just talk about LLMs.

2. Use a real Agent framework.

   Pick one framework and learn it properly.

   Recommended: LangGraph or Pydantic-AI.

   The system should include:

   - planner/router
   - retrieval node
   - Python analysis tool node
   - report generation node
   - validation/checker node
   - final output node

   Avoid building an overcomplicated multi-agent toy. Keep it practical.

3. Add RAG with biomedical sources.

   Build a small retrieval layer using:

   - marker gene reference table
   - selected review papers or curated notes
   - local project documentation
   - optional PubMed abstract retrieval if feasible

   Use Chroma, LanceDB, FAISS, or another simple vector store.

   Required behavior:

   - every LLM claim should link back to retrieved evidence
   - unsupported claims should be flagged
   - retrieved context should be visible in logs

4. Add tool calling.

   The Agent should call deterministic tools, for example:

   - load marker table
   - rank markers by cluster
   - calculate overlap with known cell-type markers
   - check mitochondrial/ribosomal/stress gene enrichment
   - generate evidence table
   - render a Markdown report

   This is crucial because JDs want LLM + deterministic tools, not pure chat.

5. Build an evaluation harness.

   This is where the candidate can stand out.

   Create a small test set:

   - 10-20 clusters from public scRNA-seq datasets
   - known or manually curated labels
   - marker evidence
   - expected uncertainty cases

   Evaluate:

   - exact/acceptable cell-type label match
   - whether evidence was cited
   - whether uncertainty was flagged
   - hallucination rate
   - reproducibility across runs
   - runtime/cost if using external models

   Acceptance bar:

   > The candidate can explain how he evaluates biomedical LLM outputs beyond "looks good."

6. Expose the system as a small API.

   Add a lightweight service:

   - `POST /annotate-clusters`
   - input: marker table or cluster summary
   - output: candidate labels, evidence, confidence/uncertainty, warnings, report path

   Use FastAPI only after the core workflow works.

   Add:

   - request/response schema
   - error handling
   - example curl command
   - basic tests

7. Make it auditable.

   Biomedical LLM roles care about trust.

   Log:

   - prompt version
   - model version
   - retrieved documents
   - tool calls
   - generated output
   - validation warnings
   - timestamp
   - input file hash if possible

   Add a trace folder or JSONL logs.

8. Add guardrails.

   Basic guardrails are enough:

   - no diagnosis claims
   - no unsupported final labels without evidence
   - force uncertainty language when marker overlap is weak
   - require deterministic tool output for final report
   - separate "candidate interpretation" from "confirmed conclusion"

9. Write a technical report.

   The report should explain:

   - problem
   - system architecture
   - data inputs
   - Agent graph
   - retrieval sources
   - evaluation design
   - failure cases
   - limitations
   - future improvements

   This matters for interviews because it gives the candidate a mature story.

10. Update the LLM/Agent CV version.

   After the demo exists, add:

   - "Built biomedical Agent workflow for single-cell cluster interpretation."
   - "Implemented RAG over marker/literature evidence."
   - "Integrated deterministic Python tools with LLM report generation."
   - "Designed evaluation set for annotation quality, uncertainty, and hallucination checks."
   - "Exposed workflow through FastAPI with auditable logs."

   Only add these after they exist.

### Suggested Timeline

- Week 1: learn LangGraph/Pydantic-AI basics and define Agent scope.
- Week 2: build deterministic marker-analysis tools.
- Week 3: add LLM orchestration and report generation.
- Week 4: add RAG and evidence logging.
- Week 5: build evaluation set and metrics.
- Week 6: add FastAPI and tests.
- Week 7: write technical report and polish README.
- Week 8: rehearse interviews and update CV.

### Interview Readiness Questions

The candidate must be able to answer:

- Why use an Agent instead of a script?
- Which parts are deterministic and which parts use LLM?
- How do you prevent hallucination?
- How do you evaluate output quality?
- What happens when retrieval evidence is weak?
- How do you log and reproduce outputs?
- What model did you use and why?
- What are the privacy/compliance risks?
- What would be needed before production use?

### Competitiveness Bar

After this plan, the candidate can credibly position as:

> A biomedical data scientist who can build LLM-assisted analysis workflows with retrieval, deterministic tools, evaluation, and audit trails.

That is much stronger than "I'm interested in LLMs."

