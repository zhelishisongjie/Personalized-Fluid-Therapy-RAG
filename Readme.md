<div align="center">
  <img src="./figures/logo.png" alt="Logo" width="200">
</div>

<h2 align="center">Reducing Errors and Fabricated Responses in Personalized Fluid Therapy with Graph Retrieval-Augmented Large Language Models</h2>

[![License](https://img.shields.io/badge/License-MIT-green)](https://opensource.org/licenses/MIT)
![Contributors](https://img.shields.io/badge/contributors-16-p)
![Version](https://img.shields.io/badge/version-1.0.0-blue) 
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Dependency](https://img.shields.io/badge/dependency-PyTorch-orange)

---

## Table of Contents
- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Knowledge Graph Setup](#knowledge-graph-setup)
- [Question datasets](#question-datasets)
- [Requirements](#requirements)
- [Model Weights](#model-weights)
- [Contact](#contact)
- [Citation](#citation)

---

## Overview

This repository contains the official implementation and resources for our paper:

**"Reducing Errors and Fabricated Responses in Personalized Fluid Therapy with Graph Retrieval-Augmented Large Language Models"**

Figure 1 illustrates the overall workflow of this study, covering three main stages: data construction, method design, and experimental evaluation. In summary, our contributions can be summarized as follows:
- We openly released two key resources for personalized fluid therapy: a systematically organized knowledge graph (PFTKG) and an expert-curated benchmark question dataset covering five clinical categories, providing a transparent and extensible foundation for application development and future research.
- We integrated KG with LLM, employing community detection and recursive knowledge summarization to construct multi-level semantic clustering and enable efficient retrieval of clinically relevant information for personalized fluid therapy.
- We systematically evaluated mainstream prompting strategies, including Vanilla LLM, CoT, RoT and DocRAG, across GPT-4o, Claude Opus 4, and Gemini 2.5 Pro, using clinically meaningful metrics such as accuracy, honesty, error composition, and response length. Extensive experiments show that GraphRAG consistently improves performance.


<div align="center">
  <img src="./figures/graphical_abstract.png" alt="Graphical Abstract" width="1200">
  <br>
  <em>Figure 1. Overview of the data preparation, methodological framework, and experimental process. Data: PFTKB is systematically transformed into PFTKG, and a clinical expert-curated fluid therapy question dataset is constructed, encompassing five distinct categories. Method: The proposed strategy detects hierarchical clinical communities in PFTKG, summarizes each community with LLMs, and vectorizes these summaries for semantic retrieval. User queries are matched to the most relevant community summary. Experiments: The performance of GraphRAG and DocRAG is compared with Vanilla, CoT, RoT on GPT-4o, Claude-opus-4, and Gemini 2.5 Pro using the expert-curated question dataset, considering accuracy, honesty, error types, and answer length.</em>
</div>

---

## Repository Structure
```bash
│ chunks.json # KG chunks for retrieval
│ Community construction.ipynb # Community detection and knowledge summary
│ community_final.json # Final community data
│ GraphRAG.ipynb # Main RAG pipeline notebook
│ PFTKG.dump # Neo4j knowledge graph dump file
│ PFTKG.json # Knowledge graph in JSON format
│ Readme.md # Project documentation
│ requirements.txt # Python dependencies
│
├─figures/
│ graphical_abstract.png
│ guide1.png
│ guide2.png
│ guide3.png
│ logo.png
│
└─questions/ # Question datasets for experiments
  KG_questions.xlsx
  KG_questions_added_dontknow.xlsx
  KG_questions_without_selections.xlsx
```

---

## Knowledge Graph Setup
This project uses a Neo4j-based knowledge graph.

**Requirements:** [Neo4j Desktop](https://neo4j.com/download/) (version 5.14.0 recommended)

1. Place `PFTKG.dump` in your project directory.
2. Create a new DBMS in Neo4j Desktop using the dump file.
- ![Guide Step 1](./figures/guide1.png)
3. Ensure your Neo4j version is 5.14.0.
- ![Guide Step 2](./figures/guide2.png)
4. Example Cypher query:
- ![Guide Step 3](./figures/guide3.png)
5. You can also export the full graph as JSON using Neo4j's export features.

---

## Question datasets

All experimental datasets and question datasets are provided in the `questions/` folder.

- **KG_questions.xlsx**: Multiple-choice question dataset
- **KG_questions_added_dontknow.xlsx**: Multiple-choice question dataset with added "don't know" options
- **KG_questions_without_selections.xlsx**: Open-ended question dataset

---

## Requirements

1. Clone this repository:
```bash
git clone https://github.com/zhelishisongjie/Personalized-Fluid-Therapy-RAG.git
cd {REPO_NAME}
```

2. Create a conda environment and install dependencies
```bash
conda create -n pftrag python=3.10
conda activate pftrag
pip install -r requirements.txt
```

## Contact
For technical questions, please open an issue or contact:  Jie Song (songjie02_09@163.com)

## Citation
If you use our code or data, please cite as follows:
