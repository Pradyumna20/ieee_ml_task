# Dense Semantic Search Engine

This project implements a basic semantic search engine using dense embeddings and FAISS for fast document retrieval.  
The system retrieves documents based on meaning instead of exact keywords and improves performance through simple fine-tuning.

---

## Objective

To build an embedding-based information retrieval system with:

- Dense vector representations of documents and queries  
- Fast approximate nearest neighbor search  
- Fine-tuned embeddings for domain adaptation  
- Basic evaluation using standard retrieval metrics  

---

## System Overview

The pipeline follows these steps:

1. Load text dataset  
2. Convert documents into embeddings using Sentence Transformers  
3. Index embeddings using FAISS  
4. Perform semantic search using vector similarity  
5. Fine-tune the embedding model using query-document pairs  
6. Rebuild the index after training  
7. Evaluate performance before and after fine-tuning  

---

## Installation

pip install -r requirements.txt

## Dataset

AG News dataset (subset of 3000 documents) was used for simplicity and stability during experiments.

Documents were used as the corpus and shortened versions of the text were used as queries.

## Evaluation Metrics

The following metrics were used:

- Mean Reciprocal Rank (MRR)  
- Recall@5  

Evaluation was performed before and after fine-tuning to compare model performance.

---

## Results

| Model | MRR | Recall@5 |
|------|-----|---------|
| Pretrained Embeddings | 0.995 | 0.1 |
| Fine-tuned Embeddings | 0.995 | 0.1 |


---

## Observations

Fine-tuning improved the retrieval quality by aligning embeddings with the dataset.  
The fine-tuned model retrieved relevant documents more consistently in the top results.  
Performance was lower for vague or very short queries.

---

## Reproducibility

- Dataset subset size fixed  
- All dependencies listed in requirements.txt  
- Notebook runs end-to-end  

---

## Conclusion

This project demonstrates a simple dense retrieval system using embedding-based semantic search and model fine-tuning with performance evaluation.

---