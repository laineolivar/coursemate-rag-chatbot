
# CourseMate — University RAG Chatbot

A locally hosted **Retrieval-Augmented Generation (RAG)** chatbot for university program information, featuring comparative retrieval experiments, LLM evaluation and an interactive Gradio interface.

## Overview

CourseMate was developed collaboratively as part of COSC2669 — Case Studies in Data Science, Master of Data Science, RMIT University (2026).

The prototype helps prospective students, current students and parents or guardians ask natural-language questions about selected university programs.

It retrieves relevant passages from a curated knowledge base and uses a local language model to generate evidence-grounded answers. It is designed to abstain when available evidence is insufficient.

> **Disclaimer:** CourseMate is an academic prototype, not an official RMIT advisory service. Always verify course and enrolment information against official university sources.

## Project Demonstration

The demonstration shows the Gradio interface and evidence-grounded question answering.

https://github.com/user-attachments/assets/853ffb35-fb7a-4854-b085-46dc314fa702

## Features

- BM25 lexical retrieval, semantic retrieval, and hybrid retrieval using Reciprocal Rank Fusion (RRF)
- Local answer generation using Llama 3.2 through Ollama
- Semantic embeddings using `nomic-embed-text`
- Interactive Gradio chatbot interface
- Retrieval, generation, robustness, and readability evaluation
- Persona-level performance comparisons and error analysis

## System Architecture

```mermaid
flowchart TD
    A["User question"] --> B["Retrieval pipeline"]
    K["Curated knowledge base"] --> B
    B --> C["Top 3 passages"]
    C --> D["Prompt construction"]
    D --> E["Llama 3.2 via Ollama"]
    E --> F["Answer or abstention"]
    F --> G["Gradio interface"]
```

BM25, hybrid and semantic retrieval were evaluated comparatively. The refined prototype uses semantic retrieval based on the reported retrieval results.

## Technology Stack

| Component | Technology |
|---|---|
| Language and environment | Python, Jupyter Notebook |
| Data processing | pandas, NumPy |
| Lexical retrieval | `rank-bm25` |
| Semantic embeddings | `nomic-embed-text` |
| Hybrid retrieval | Reciprocal Rank Fusion |
| Answer generation | Ollama, `llama3.2:3b` |
| Generation evaluation | DeepEval, `qwen3:1.7b` |
| Interface | Gradio |
| Version control | Git, GitHub |

## Repository Structure

```text
coursemate-rag-chatbot/
├── README.md
├── .gitignore
├── requirements.txt
└── CourseMate/
    ├── 01_walert_reproduction.ipynb
    ├── 02_baseline_evaluation.ipynb
    ├── 03_coursemate_rag.ipynb
    ├── passages_WIL20.csv
    ├── topics_WIL20.csv
    └── qrels_WIL20.txt
```

| File | Purpose |
|---|---|
| [01_walert_reproduction.ipynb](CourseMate/01_walert_reproduction.ipynb) | Reproduces the Walert retrieval and generation pipeline |
| [02_baseline_evaluation.ipynb](CourseMate/02_baseline_evaluation.ipynb) | Baseline BM25 retrieval and generation evaluation |
| [03_coursemate_rag.ipynb](CourseMate/03_coursemate_rag.ipynb) | Integrated retrieval comparisons, evaluation and Gradio interface |
| `CourseMate/passages_WIL20.csv` | Curated program-information passages |
| `CourseMate/topics_WIL20.csv` | Questions and persona metadata |
| `CourseMate/qrels_WIL20.txt` | Relevance judgements |
| [requirements.txt](requirements.txt) | Python dependencies |

## Getting Started

### Prerequisites

- Python and Jupyter Notebook
- [Ollama](https://ollama.com/download) installed and running locally
- Permission to use the included knowledge-base and evaluation files
- Sufficient local resources to run the chosen models

### 1. Download the Repository

```bash
git clone https://github.com/laineolivar/coursemate-rag-chatbot.git
cd coursemate-rag-chatbot
```

Alternatively, download the ZIP from GitHub and open a terminal in the extracted repository directory.

### 2. Install Python Dependencies

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` instead.

### 3. Download Ollama Models

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
ollama pull qwen3:1.7b
```

Ensure Ollama is running on `http://localhost:11434`.

The Qwen model is used for generation evaluation; it may not be needed for every interactive demonstration.

### 4. Run CourseMate

The notebooks and their input files are in the `CourseMate` subdirectory.

Run Jupyter from that directory so relative file paths can resolve:

```bash
cd CourseMate
jupyter notebook
```

Open `03_coursemate_rag.ipynb` and execute the relevant cells in order.

The final Gradio section launches the chatbot.

For local-only use, change:

```python
demo.launch(share=True)
```

to:

```python
demo.launch(share=False)
```

Evaluation cells can be resource-intensive and may write result CSVs to the working directory.

For the optional Walert reproduction, obtain `collection.csv`, `topics.csv` and `qrels.txt` from the [original Walert project](https://github.com/rmit-ir/walert), subject to its data-sharing terms.

**Reproducibility note:** These instructions reflect the repository structure and documented dependencies. A full clean-install run has not yet been independently verified.

## Evaluation Framework

The reported knowledge base contains **45 curated passages** for selected RMIT Design and Business programs.

The evaluation set includes **70 questions**, of which 51 are answerable and 19 are out of the knowledge base (out-of-KB).

| Persona | Answerable | Out-of-KB |
|---|---:|---:|
| Prospective student | 20 | 9 |
| Current student | 19 | 8 |
| Parent or guardian | 12 | 2 |
| **Total** | **51** | **19** |

### Retrieval Performance

| Method | Hit@3 | Recall@3 | NDCG@3 |
|---|---:|---:|---:|
| BM25 | 0.804 | 0.735 | 0.706 |
| Hybrid (RRF) | 0.843 | 0.784 | 0.767 |
| **Semantic** | **0.882** | **0.843** | **0.781** |

Semantic retrieval improved Hit@3 by **7.8 percentage points** over BM25, corresponding to 45 versus 41 successful top-three retrievals among 51 answerable questions.

### Generation Evaluation

DeepEval was applied to a stratified sample of **12 answerable questions**, four from each persona.

| Metric | BM25 | Semantic |
|---|---:|---:|
| Answer relevancy | 0.861 | 0.847 |
| Faithfulness | 0.972 | 1.000 |

Faithfulness increased in this sample while answer relevancy declined slightly.

The small sample and automated LLM judging limit generalisability. The reported faithfulness score does **not** imply that every answer is factually correct.

### Robustness and Readability

| Metric | Reported Result |
|---|---:|
| Robustness accuracy | 88.6% |
| Out-of-KB abstention | 73.7% |
| False abstention | 5.9% |
| Flesch Reading Ease | 19.41 |
| Flesch-Kincaid Grade Level | 18.06 |

The prototype attempted answers for 26.3% of unsupported questions.

Readability scores also indicated relatively complex responses, motivating improvements to abstention and clarity.

*All figures are results reported from the original project experiments and have not been independently reproduced for this repository review.*

## My Contributions

The following describes my work within the collaborative project:

- Reproduced the initial Walert RAG pipeline
- Implemented and refined CourseMate's retrieval and generation pipeline
- Compared BM25, semantic and hybrid retrieval using quantitative metrics
- Analysed retrieval performance across user personas
- Conducted generation evaluation with DeepEval and a local LLM judge
- Developed the interactive Gradio interface
- Documented evaluation results, limitations and technical recommendations

## Limitations and Future Work

- Expand knowledge-base coverage to additional programs
- Investigate program-specific retrieval failures
- Improve out-of-KB abstention behaviour
- Simplify generated answers for accessibility
- Increase evaluation sample sizes and improve reproducibility
- Conduct usability testing with representative users

## Contributors and Acknowledgements

CourseMate was developed collaboratively by **Ghislaine Olivar, Sara Joshi, Zois Stavrakas and Suzy Doan** as part of COSC2669 — Case Studies in Data Science at RMIT University (2026).

The initial implementation was informed by the [Walert repository](https://github.com/rmit-ir/walert) and its [associated research paper](https://doi.org/10.1145/3627508.3638309).

### Sharing and Attribution

This repository contains project notebooks and curated evaluation materials.

Public redistribution of collaborative work, university-provided material and reproduced source passages should be confirmed with the relevant contributors and rights holders.

Where material cannot be redistributed, replace it with appropriately licensed examples or provide links to the authoritative source.

## Disclaimer

CourseMate is an academic research prototype, **not an official RMIT advisory service**.

Program information and generated answers should be checked against official university sources before making academic or enrolment decisions.
