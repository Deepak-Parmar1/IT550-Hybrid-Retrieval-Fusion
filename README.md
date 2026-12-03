# Reproducing and Improving Hybrid Retrieval Fusion

IT550 (Information Retrieval) course project. Compares BM25, dense retrieval, hybrid fusion
(convex combination and Reciprocal Rank Fusion) and cross-encoder re-ranking on the BEIR **SciFact** dataset.

## Results (SciFact test, 300 queries)

| Method | NDCG@10 | MRR@10 | MAP@10 | Recall@10 |
|---|---|---|---|---|
| BM25 (k1=0.9, b=0.4) | 0.6488 | 0.6162 | 0.6040 | 0.7707 |
| Dense (all-MiniLM-L6-v2 + FAISS) | 0.6451 | 0.6047 | 0.5959 | 0.7833 |
| **Hybrid CC (alpha=0.5)** | **0.7192** | **0.6875** | **0.6768** | **0.8349** |
| RRF (k=60) | 0.6884 | 0.6537 | 0.6434 | 0.8126 |
| Hybrid + Cross-Encoder | 0.6892 | 0.6586 | 0.6437 | 0.8122 |

## Repository contents

- `IT550_Reproducing_and_Improving_Hybrid_Retrieval_Fusion.ipynb` - full code (data loading, all five systems, alpha sweep, plots)
- `IT550_Project_Report.pdf` - project report
- `results/` - CSV outputs (`bm25_results.csv`, `dense_results.csv`, `hybrid_cc_results.csv`, `rrf_results.csv`, `alpha_optimization.csv`, `cross_encoder_results.csv`, `final_comparison.csv`)
- `project_graphs/` - generated comparison figures
- `requirements.txt`

## How to run

1. Open the notebook in Google Colab (GPU runtime recommended).
2. Run all cells. SciFact is downloaded automatically via BEIR.
3. Outputs (CSV files and `project_graphs/`) are written to the working directory.

Or locally: `pip install -r requirements.txt` then `jupyter notebook`.

## Author

Deepak Parmar
