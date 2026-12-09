# LegalPulse

**Explainable Version Comparison, Contradiction Detection and Risk-Ranked Change Impact for Contracts**

[Live Demo](https://legalpulse-one.vercel.app/) · [GitHub Repository](https://github.com/Khushi-saraswat-007/legalpulse)

An AI-powered research prototype for intelligent contract review and change analysis.

## Overview

LegalPulse is an experimental AI-assisted contract analysis pipeline that identifies changes between contract versions, screens clauses for potential contradictions, traces dependencies, and ranks changes by explainable risk indicators. It is designed to support human review rather than provide legal advice or replace qualified legal professionals.

## Research pipeline

```mermaid
flowchart TD
    A[Old and new contract versions] --> B[Clause extraction and structured metadata]
    B --> C[Structure-aware clause alignment]
    B --> D[Clause-pair contradiction screening]
    C --> E[Semantic change classification]
    B --> F[Typed dependency graph]
    E --> G[Change impact tracing]
    F --> G
    D --> H[Explainable risk ranking]
    G --> H
    E --> H
    H --> I[Ranked review report]
```

### 1. Contract extraction and version comparison

- Accepts PDF, DOCX and plain-text contract inputs.
- Extracts clauses and structured metadata.
- Compares bag-of-words (BoW), Sentence-BERT (SBERT) and LEGAL-BERT representations using cosine similarity.
- Uses the Hungarian algorithm for global one-to-one clause assignment.
- Applies a structure-aware matching pass using heading, numbering, clause-type and neighboring alignment cues.
- Identifies added, deleted and modified clauses and examines semantic changes such as numerical values and obligations.

### 2. Contradiction detection

- Screens candidate clause pairs using natural language inference (NLI).
- Uses a DeBERTa-v3 cross-encoder and compares pretrained and ContractNLI-fine-tuned variants.
- Distinguishes entailment, contradiction and neutral predictions.
- Includes an offline rule-based alternative.
- Treats contradiction predictions as experimental review flags, not established legal conclusions.

### 3. Dependency graph and risk-ranked impact

- Represents clause relationships through explicit cross-references, shared defined terms and shared parties.
- Traces potentially affected clauses after a change.
- Combines change type, impact breadth, contradiction indicators and semantic cues in a transparent risk score.
- Reports the components of the score to support human interpretation.

## Evaluation

The study uses the Contract Understanding Atticus Dataset (CUAD), ContractNLI, synthetic rewrite stress tests and planted clause conflicts. Sixteen CUAD contracts were divided into eight development and eight held-out contracts.

### Selected reported findings

| Evaluation | Baseline | Compared configuration |
| --- | ---: | ---: |
| BoW correct alignment, 70% word replacement | 38% | 84% with structure-aware pass |
| SBERT correct alignment, 70% word replacement | 58% | 88% with structure-aware pass |
| ContractNLI development accuracy | 0.651 pretrained | 0.943–0.947 fine-tuned |
| Held-out planted conflicts detected | 10/12 pretrained | 5–6/12 fine-tuned |

The current dependency graph configuration reported precision **0.38**, recall **0.21**, and F1 **0.27** on a small in-pool evaluation. These figures are not evidence of production-grade legal accuracy.

The rewrite benchmark uses synthetic edits. The ContractNLI results are development-set results, not official test-set scores. Fine-tuning improved in-domain development performance but reduced detection of planted conflicts in the held-out clause-pair evaluation.

## Implementation

The research pipeline is implemented in Python. It uses document extraction, structured JSON interfaces, embedding-based matching, natural language inference and graph-based reasoning. Consult the dependency manifests and entry points included in the repository for the specific environment and execution commands.

## Reproducibility and availability

The manuscript reports experiments against a specific implementation snapshot. The original reported snapshot did not publicly include the fine-tuning and scoring scripts or the labeled and planted clause pairs. Consequently, the availability of the implementation alone does not establish full reproducibility of every reported result. Additional experimental artifacts may be made available separately.

Dataset resources:

- [CUAD](https://www.atticusprojectai.org/cuad)
- [ContractNLI](https://stanfordnlp.github.io/contract-nli/)

Use the datasets and model weights in accordance with their respective terms and licenses.

## Limitations

- The real clause-pair evaluation is small: 60 pairs, including 58 compatible pairs and two override pairs, with no naturally occurring contradictions in that sample.
- Planted conflicts and synthetic rewrites do not establish performance on naturally occurring contractual disputes or revisions.
- The official ContractNLI test split was not evaluated in the reported study.
- Annotations have not been validated by qualified legal professionals.
- Graph evaluation is limited in scope; risk weights are manually specified and have not been empirically validated.
- Extraction depends on document structure and does not support scanned documents in the reported implementation.

## Intended use

LegalPulse is a research prototype for contract review assistance. Its outputs require human verification. It is not a legal opinion, a substitute for professional advice, or a validated automated legal decision system.

## Project Team

Developed by B.Tech Computer Science and Engineering students at GLA University, Mathura.

| Team member | Role |
| --- | --- |
| Khushi Saraswat | Version comparison and evaluation |
| Navya Garg | Research and development |
| Ayushi Sharma | Research and development |

**Research Mentor:** Dr. Chhavi Bajpai

## Future Scope

- Validate clause annotations with qualified legal professionals.
- Evaluate naturally occurring contract revisions and contradictions.
- Improve dependency graph precision and recall.
- Calibrate risk scores using expert-reviewed examples.
- Extend extraction to scanned contracts.

## Contributions

Issues and suggestions are welcome. Please avoid uploading confidential contracts or personal information to public issues.
