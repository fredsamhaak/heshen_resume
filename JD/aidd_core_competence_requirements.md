# AIDD Core Competence Requirements

Source: `JD/260522_FTJ_JD.pdf`

Scope: extracted from the AIDD, AI drug discovery, AI-for-pharma, antibody/RNA/protein design, druggability screening, and innovation-drug AI roles in the JD packet. Traditional bioinformatics and general medical LLM roles are only reflected where they overlap with drug R&D.

Main PDF coverage: the AIDD-heavy examples are concentrated in the sections covering AI+Bio algorithms, siRNA/small-nucleic-acid design, AI drug prediction and screening, antibody/protein/peptide design, target discovery, and innovation-drug AI tooling.

## One-Sentence Summary

AIDD-related roles expect a hybrid profile: drug-discovery domain understanding, molecular/biological data modeling, modern deep learning or generative AI skill, engineering delivery ability, and the capacity to translate biology/chemistry problems into computable workflows.

## Core Competence Map

| Competence area | Core requirements | Typical evidence expected |
|---|---|---|
| Drug R&D problem framing | Understand target discovery, molecular design, ADMET evaluation, virtual screening, druggability screening, antibody/peptide/RNA drug design, drug response prediction, and biomarker or target translation. | Can explain a drug-discovery scenario as a data/modeling problem; can define inputs, labels, objectives, constraints, validation metrics, and downstream experimental use. |
| AI/ML modeling | Build or apply ML/DL models for molecular property prediction, molecular generation, sequence design, structure prediction, target/drug binding prediction, and screening prioritization. | Project experience with GNN, Transformer, diffusion models, generative models, reinforcement learning, protein language models, or supervised predictive models. |
| Molecular representation | Work with SMILES, SELFIES, molecular graphs, 3D conformations, protein/RNA/antibody sequences, structures, physicochemical features, and multi-modal biological data. | Practical familiarity with molecule or sequence featurization, embedding, structure-aware modeling, and model evaluation across molecular or biological modalities. |
| AIDD toolchain | Use or integrate computational chemistry, cheminformatics, bioinformatics, and AI-for-science tools. | RDKit, AutoDock, Rosetta, GROMACS, AlphaFold, ESM, BLAST, HMMER, PDB, SAbDab, TCGA, GDSC, CCLE, PyTorch, TensorFlow, JAX, scikit-learn, Linux, Python. |
| Data engineering for drug discovery | Clean, standardize, integrate, and trace internal experimental data and public datasets; build high-quality datasets for model training and feedback loops. | Experience building data pipelines, feature engineering, database maintenance, high-throughput screening data processing, or AI-design/wet-lab-validation/data-feedback loops. |
| Model evaluation and reliability | Evaluate accuracy, generalization, interpretability, computational efficiency, and biological plausibility. | Can design validation schemes, compare baselines, check out-of-distribution behavior, interpret key molecular/sequence features, and connect model output to experimental hypotheses. |
| Engineering and deployment | Move models from notebooks into usable workflows, APIs, platforms, or internal tools; support model training, inference, deployment, and iteration. | Familiarity with Linux, Docker, Kubernetes, MLOps, HPC/cloud, model-serving APIs, distributed training, model optimization, and reproducible code/report delivery. |
| Biomedical domain depth | Know enough biology, medicinal chemistry, pharmacokinetics, immunology, RNA biology, protein/antibody structure, or multi-omics to avoid shallow modeling. | Can communicate with chemists, biologists, pharmacologists, clinicians, or wet-lab teams; can judge whether AI outputs are biologically plausible. |
| LLM/Agent crossover | Some roles expect biomedical LLM, RAG, Agent workflow, tool invocation, knowledge graph, and automated scientific-workflow orchestration. | Experience designing agents that call molecular docking tools, biological databases, simulation platforms, or internal analysis workflows; prompt engineering or model fine-tuning is a plus. |
| Cross-functional delivery | Collaborate with biology, chemistry, clinical, data engineering, and platform teams; write technical documents, patents, papers, reports, and internal training material. | Evidence of project ownership, documentation, communication, mentoring, or cross-functional delivery in real drug R&D settings. |

## Recurring Technical Themes

1. Molecular property and ADMET prediction.
2. Molecular generation and optimization.
3. Virtual screening and druggability screening.
4. Target discovery and target/drug binding prediction.
5. Protein, antibody, peptide, RNA, siRNA, or mRNA sequence/structure design.
6. Antibody affinity maturation, humanization, stability, aggregation, immunogenicity, and de novo design.
7. Multi-omics, protein, structure, physicochemical, and experimental ADME data fusion.
8. AI-assisted literature, database, knowledge graph, and Agent workflows for biomedical R&D.
9. Model interpretability and biologically testable hypothesis generation.
10. Wet-lab feedback loops and data traceability.

## Baseline Requirements

- Education: usually master's or PhD in bioinformatics, computational biology, biomedical engineering, computer science, AI, machine learning, applied mathematics, biology, or related fields. PhD is repeatedly preferred for senior/scientist roles.
- Programming: strong Python is the default; R is often useful; C/C++ appears as a plus in some sequence-design roles.
- ML stack: PyTorch or TensorFlow is repeatedly required; JAX appears in more advanced model-development roles.
- Environment: Linux development ability is expected; Docker, HPC, cloud, MLOps, and model serving are differentiators.
- Biology/chemistry literacy: enough drug R&D context to understand targets, molecules, proteins, RNA, antibodies, ADMET, screening, and experimental validation.
- Communication: ability to work with biologists, chemists, pharmacokinetics experts, clinicians, data engineers, and software/platform teams.

## Strong Differentiators

- Real AIDD project experience, especially projects that reached wet-lab validation, internal platform use, or production-like deployment.
- Publications, patents, or open-source projects in AI, computational biology, bioinformatics, cheminformatics, or AI for Science.
- Hands-on use of RDKit, molecular docking, molecular dynamics, protein structure tools, antibody modeling tools, or public drug-response databases.
- Experience with GNN, Transformer, diffusion, protein language models, generative molecular design, or reinforcement learning in molecular/biological contexts.
- Experience with RNA/siRNA/mRNA design, antibody drug design, immunology-driven molecule screening, or large-molecule drug design.
- Ability to build reproducible pipelines and evaluation systems, not just train models.

## Senior or Lead-Level Expectations

- Convert vague scientific requirements into algorithmic tasks and deliverable workflows.
- Own end-to-end model development: data definition, cleaning, feature representation, training, evaluation, deployment, and iteration.
- Build or improve an AI drug-discovery platform rather than only run isolated experiments.
- Lead cross-functional collaboration across AI, biology, chemistry, pharmacology, clinical, and engineering teams.
- Track frontier methods such as AlphaFold, ESM, BioNeMo, protein language models, diffusion models, LLM agents, and knowledge graphs, then judge whether they are useful for specific drug R&D scenarios.
- Produce durable technical assets: reproducible code, analysis reports, model documentation, patents, papers, internal standards, or training material.

## Role Clusters Seen in the JD Packet

### AI+Bio Model and Agent Engineer

Focus: LLM/Agent workflows for biomedical R&D, autonomous tool invocation, biological databases, molecular docking, simulation platforms, knowledge graphs, and model/tool orchestration.

Most important competence: system design plus enough biology/chemistry to turn scientific questions into tool-using AI workflows.

### Small Nucleic Acid / RNA Design Bioinformatics Lead

Focus: siRNA, mRNA, oligonucleotide sequence design, target/off-target prediction, homology comparison, sequence features, chemical modification, screening data analysis, and sequence-activity databases.

Most important competence: RNA biology plus sequence algorithms, high-throughput analysis, and AI-assisted design.

### Small-Molecule AIDD / Druggability Screening Engineer

Focus: molecular property prediction, molecular generation, virtual screening, ADMET modeling, SMILES/SELFIES/molecular graphs/3D conformations, GNN, Transformer, diffusion models, and model evaluation.

Most important competence: molecular ML and cheminformatics toolchain, with credible validation and deployment ability.

### Antibody / Protein / Peptide AI Scientist

Focus: antibody design, affinity maturation, CDR design, humanization, stability, aggregation, immunogenicity, protein/peptide structure modeling, de novo design, and multi-modal data fusion.

Most important competence: immunology or protein/antibody domain depth plus generative or structure-aware modeling.

### Target Discovery and Translational AI Scientist

Focus: multi-omics data, target discovery, drug response prediction, mechanism interpretation, biomarker/target translation, and disease biology.

Most important competence: computational biology plus interpretable models that connect biological data to actionable drug R&D decisions.

### Innovation-Drug AI Tooling Expert

Focus: applying and optimizing AI tools inside actual drug R&D pipelines, training internal teams, integrating with biological/chemical/clinical workflows, and producing reusable technical assets.

Most important competence: practical AI tool adoption, cross-functional delivery, and understanding of full drug-development workflows.

## Practical Reading for Candidate Positioning

For AIDD roles, a resume should not only say "machine learning" or "bioinformatics." It should show, with evidence, which of these bridges the candidate can actually cross:

1. Biology/chemistry problem to computable task.
2. Raw experimental/public data to model-ready dataset.
3. Molecule/sequence/structure to meaningful representation.
4. Model output to biological interpretation or screening priority.
5. Prototype code to reproducible workflow, API, platform, report, or decision-support tool.

The strongest AIDD positioning is therefore not pure algorithm branding. It is "AI/ML applied to drug-discovery decisions with reproducible data pipelines, domain-aware validation, and cross-functional delivery."
