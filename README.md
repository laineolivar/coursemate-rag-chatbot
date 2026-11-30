# CourseMate — University RAG Chatbot

## Overview

CourseMate is a locally hosted Retrieval-Augmented Generation (RAG) chatbot designed to help prospective students, current students and parents/guardians access university program information through natural language queries.

Developed as a collaborative Work Integrated Learning project for the Master of Data Science at RMIT University in 2026, the project investigates the effectiveness of different retrieval strategies and evaluates the reliability of LLM-generated responses.

## Key Features

- Natural language question answering
- Local LLM inference using Ollama and Llama 3.2
- BM25, semantic and hybrid retrieval comparison
- Reciprocal Rank Fusion (RRF)
- Evidence-grounded answer generation
- Out-of-knowledge-base abstention
- Interactive Gradio chatbot interface
- Retrieval, generation, robustness and readability evaluation

## Technology Stack

Python, Jupyter Notebook, Ollama, Llama 3.2, Nomic Embed Text, rank_bm25, DeepEval, Gradio, pandas, Git and GitHub.

## System Architecture

1. A user submits a natural language question.
2. The retrieval pipeline identifies relevant passages from the knowledge base.
3. The top-ranked passages are incorporated into the generation prompt.
4. Llama 3.2 generates an evidence-grounded response or attempts to abstain when evidence is insufficient.
5. The response is displayed through the Gradio interface.

## Evaluation Framework

The prototype was evaluated using 45 knowledge-base passages and 70 test questions, comprising 51 answerable questions and 19 out-of-knowledge-base questions across three user personas.

Evaluation included Hit@3, Recall@3, NDCG@3, Answer Relevancy, Faithfulness, abstention, hallucination and readability metrics.

## Key Findings

Semantic retrieval achieved the strongest overall retrieval performance and was selected for the refined prototype. Improved retrieval did not necessarily translate into improved answer relevancy, highlighting the importance of evaluating retrieval and generation independently.

## My Contributions

- Reproduced the initial Walert retrieval pipeline.
- Implemented and refined the RAG pipeline.
- Implemented and compared BM25, semantic and hybrid retrieval.
- Conducted retrieval evaluation and persona-level performance analysis.
- Evaluated answer relevancy and faithfulness using DeepEval.
- Developed the interactive Gradio chatbot interface.
- Documented evaluation findings, limitations and technical recommendations.

## Limitations and Future Work

- Limited knowledge-base coverage.
- Small generation evaluation sample due to computational constraints.
- Inconsistent abstention for unsupported questions.
- High linguistic complexity of generated responses.
- Further evaluation with real users is required.

## Acknowledgements

Developed collaboratively by Ghislaine Olivar, Sara Joshi, Zois Stavrakas and Suzy Doan as part of COSC2669 — Case Studies in Data Science at RMIT University.

The initial retrieval approach was informed by the Walert research project (https://doi.org/10.1145/3627508.3638309).

CourseMate is an academic research prototype and is not an official RMIT service.
