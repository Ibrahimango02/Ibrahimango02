# Ibrāhīm Īssā

Machine learning engineer working on biomedical AI. B.Eng. Software
Engineering (Co-op), McMaster University.

### Research interests

- Machine learning for biomedical data, disease diagnosis, and drug discovery
- Medical image analysis (DICOM, radiology)
- Biomedical LLMs and clinical information extraction
- Trustworthy and interpretable machine learning for healthcare

### What I work on

- Machine learning: PyTorch, multi-label classification, interpretability
  (gradient-based attention maps), model evaluation
- Medical imaging: DICOM pipelines, OpenCV, preprocessing and
  augmentation for radiographs
- LLM and agentic systems: structured extraction, tool calling,
  multi-agent workflows, Anthropic API, Gemini (Google ADK)
- Healthcare data: HL7 v2, FHIR, EMR integrations, PHI handling
  and audit trails
- Engineering: Python, FastAPI, PostgreSQL, Docker, AWS, Temporal

### Featured Projects

| Project | Stack | Description |
| --- | --- | --- |
| [Drug–Protein Binding Affinity](https://github.com/Ibrahimango02/drug-protein-binding) | Python · PyTorch · ESM-2 · RDKit · MMseqs2 | Benchmark of similarity baselines, an ESM-2 protein-language-model network and a combined model on 25,224 BindingDB dissociation constants, under six train/test splits of increasing strictness. The split dominates the score: the combined model cuts 43% of a mean predictor's error under a random split and 11% when no homologous protein is available for training. The network lost to a similarity baseline on all six splits; blending the two beat both parents everywhere, under paired bootstrap intervals required to agree across nine RNG seeds. Includes a per-pair error analysis. |
| [Antiviral Activity Prediction](https://github.com/Ibrahimango02/antiviral-activity-prediction) | Python · PyTorch · RDKit · scikit-learn | Graph neural network benchmarked against Morgan fingerprint baselines on the MoleculeNet HIV dataset (41,120 molecules, 3.5% active), using leakage-safe scaffold splits. The GNN did not outperform the baselines: AUPRC 0.348 ± 0.043, against 0.395 ± 0.021 (random forest) and 0.366 ± 0.024 (logistic regression), with no pairwise difference statistically significant. Includes a per-molecule error analysis. |
| [Chest X-Ray Diagnostic Tool](https://github.com/Ibrahimango02/X-Ray-Assist) | Python · PyTorch · Flask · Next.js · DICOM | Multi-label thoracic pathology detection (atelectasis, pneumonia, pleural effusion, cardiomegaly) built on a pretrained TorchXRayVision DenseNet-121, trained on public datasets including MIMIC-CXR and CheXpert, with a published mean AUROC of 0.85 on these four conditions. Gradient-based attention maps give visual localization for review. Undergraduate capstone, supervised by Dr. Mehdi Moradi. |
| [Healthcare Intake Orchestration Workflow](https://github.com/Ibrahimango02/healthcare-referral-pipeline) | Python · Temporal · HL7 · FHIR · Anthropic API · AWS Lambda | Temporal workflow that ingests HL7/FHIR referrals, extracts fields with an LLM agent step, validates them via AWS Lambda, and writes records to a FHIR server, with durable retries and clinician-review signals. |

### Education

**McMaster University** — B.Eng. Software Engineering (Co-op), 2024.
Dean's Honour List. Coursework in machine learning, probability and
statistics, signals and systems.

[LinkedIn](https://linkedin.com/in/ibrahim-k-issa) · ibrahim.issa1072@gmail.com
