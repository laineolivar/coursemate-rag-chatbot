# CourseMate — University RAG Chatbot

A locally hosted Retrieval-Augmented Generation (RAG) chatbot for university program information, with comparative retrieval experiments, LLM evaluation and an interactive Gradio interface.

## Overview

CourseMate was developed as a collaborative Work Integrated Learning project for the Master of Data Science at RMIT University in 2026. It helps prospective students, current students and parents or guardians find information about selected university programs through natural-language questions.

The prototype retrieves relevant passages from a curated knowledge base and uses a local language model to generate answers grounded in the retrieved evidence. It is designed to abstain when supporting information is insufficient.

## Project Demonstration

The following demonstration showcases CourseMate's interactive
Gradio interface and evidence-grounded question answering.


https://github.com/user-attachments/assets/853ffb35-fb7a-4854-b085-46dc314fa702


## Features

- BM25 lexical retrieval, semantic retrieval and hybrid retrieval using Reciprocal Rank Fusion (RRF)
- Local answer generation with Llama 3.2 via Ollama
- Semantic embeddings using Nomic Embed Text
- Interactive Gradio chatbot interface
- Retrieval, generation, robustness and readability evaluation
- Persona-level performance analysis and error analysis

## System Architecture

```mermaid
flowchart TD
    A[User question] --> B[Retrieval pipeline]
    K[Curated knowledge base] --> B
    B --> C[Top 3 evidence passages]
    C --> D[Prompt construction]
    D --> E[Llama 3.2 via Ollama]
    E --> F[Answer or abstention]
    F --> G[Gradio interface]
```

The refined prototype uses semantic retrieval, selected after comparison with BM25 and hybrid retrieval.

## Technology Stack

| Component | Technology |
|---|---|
| Language and environment | Python, Jupyter Notebook |
| Data processing | pandas, NumPy |
| Lexical retrieval | rank-bm25 |
| Semantic retrieval | nomic-embed-text |
| Hybrid retrieval | Reciprocal Rank Fusion |
| Generation | Ollama, llama3.2:3b |
| Generation evaluation | DeepEval, qwen3:1.7b |
| Interface | Gradio |
| Version control | Git, GitHub |

## Repository Structure

| File | Description |
|---|---|
| [01_walert_reproduction.ipynb](01_walert_reproduction.ipynb) | Reproduction of the Walert retrieval and generation pipeline |
| [02_baseline_evaluation.ipynb](02_baseline_evaluation.ipynb) | Initial BM25 retrieval and generation evaluation |
| [03_coursemate_rag.ipynb](03_coursemate_rag.ipynb) | Integrated retrieval comparison, evaluation and Gradio interface |
| `passages_WIL20.csv` | Curated program-information passages |
| `topics_WIL20.csv` | Evaluation questions and persona metadata |
| `qrels_WIL20.txt` | Ground-truth relevance judgements |
| [requirements.txt](requirements.txt) | Python dependencies |

## Getting Started

### Prerequisites

- Python and Jupyter Notebook
- [Ollama](https://ollama.com/download), installed and running locally
- The final project datasets, placed alongside the notebooks

### 1. Download the Repository

Use **Code → Download ZIP** on GitHub, extract the archive and open a terminal in the extracted directory.

### 2. Install Dependencies

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate the environment using `.venv\Scripts\activate` instead.

### 3. Download the Ollama Models

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
ollama pull qwen3:1.7b
```

Ensure Ollama is running on `http://localhost:11434` before executing the notebooks.

### 4. Run CourseMate

```bash
jupyter notebook
```

Open `03_coursemate_rag.ipynb` and execute the relevant cells in order.

The final Gradio section launches the chatbot. For local-only use, change:

```python
demo.launch(share=True)
```

to:

```python
demo.launch(share=False)
```

The evaluation cells may take considerable time on local hardware and generate CSV result files in the working directory.

To run the optional Walert reproduction notebook, obtain `collection.csv`, `topics.csv` and `qrels.txt` from the [original Walert project](https://github.com/rmit-ir/walert), subject to its data-sharing terms.

## Evaluation Framework

The knowledge base contains 45 curated passages covering selected RMIT Design and Business programs.

The final evaluation set contains 70 questions: 51 answerable and 19 out-of-knowledge-base (out-of-KB) questions.

| Persona | Answerable | Out-of-KB |
|---|---:|---:|
| Prospective student | 20 | 9 |
| Current student | 19 | 8 |
| Parent/guardian | 12 | 2 |
| **Total** | **51** | **19** |

### Retrieval Performance

| Method | Hit@3 | Recall@3 | NDCG@3 |
|---|---:|---:|---:|
| BM25 | 0.804 | 0.735 | 0.706 |
| Hybrid | 0.843 | 0.784 | 0.767 |
| **Semantic** | **0.882** | **0.843** | **0.781** |

Semantic retrieval improved Hit@3 by 7.8 percentage points over BM25, increasing successful top-three retrievals from 41 to 45 of 51 answerable questions.

### Generation Evaluation

DeepEval was applied to a stratified sample of 12 answerable questions, with four questions per persona.

| Metric | BM25 | Semantic |
|---|---:|---:|
| Answer Relevancy | 0.861 | 0.847 |
| Faithfulness | 0.972 | 1.000 |

Faithfulness improved while Answer Relevancy decreased slightly. This illustrates why retrieval and generation quality should be evaluated independently.

The small sample and automated LLM judge limit generalisability. The faithfulness score does not establish universal factual accuracy.

### Robustness and Readability

| Metric | Reported Result |
|---|---:|
| Robustness accuracy | 88.6% |
| Out-of-KB abstention | 73.7% |
| False abstention | 5.9% |
| Flesch Reading Ease | 19.41 |
| Flesch-Kincaid Grade Level | 18.06 |

The system attempted answers to 26.3% of unsupported questions, and readability scores indicated that responses were relatively complex. Both findings identify opportunities for further refinement.

## My Contributions

- Reproduced the initial Walert RAG pipeline.
- Implemented and refined the CourseMate retrieval and generation pipeline.
- Compared BM25, semantic and hybrid retrieval using quantitative metrics.
- Analysed retrieval performance across user personas.
- Conducted generation evaluation using DeepEval and a local LLM judge.
- Developed the interactive Gradio interface.
- Documented evaluation findings, limitations and technical recommendations.

## Limitations and Future Work

- Expand knowledge-base coverage beyond the selected programs.
- Address program-specific retrieval failures.
- Improve abstention behaviour for unsupported questions.
- Simplify generated responses to improve accessibility.
- Expand generation evaluation and improve reproducibility.
- Conduct user testing to assess practical usefulness.

## Contributors and Acknowledgements

CourseMate was developed collaboratively by Ghislaine Olivar, Sara Joshi, Zois Stavrakas and Suzy Doan as part of COSC2669 — Case Studies in Data Science at RMIT University.

The initial implementation was informed by the [Walert repository](https://github.com/rmit-ir/walert) and its [associated research paper](https://doi.org/10.1145/3627508.3638309).

## Disclaimer

CourseMate is an academic research prototype, not an official RMIT advisory service. Program information and generated answers should be verified against official university sources before being used for academic or enrolment decisions.
