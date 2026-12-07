# Day 2 – Mini Semantic Search Engine using FAISS

## Files
- `assignment.ipynb` – notebook covering embedding generation, FAISS indexing, semantic search tests, and interactive CLI.
- `theory_answers.md` – answers to the three bonus reflection questions.
- `requirements.txt` – required Python packages.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open `assignment.ipynb` in Jupyter or VS Code and select the `.venv` Python kernel. Run the notebook cells in order.

The interactive CLI cell accepts repeated queries and exits when you type `exit`.

## Notes
- The knowledge base contains 12 example support sentences, so the embedding matrix should have shape `(12, 384)`.
- `IndexFlatL2` is an exact search index. It is not an approximate nearest-neighbour index.
- The search function prints squared L2 distances. With normalized vectors, smaller distances indicate greater similarity.
