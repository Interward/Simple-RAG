# Small RAG assistant for video game mysteries

Final project for *Generative AI culture and ecosystems*. A small Retrieval-Augmented Generation (RAG) assistant that answers questions about three fictional mystery and puzzle games (*The Hollow Lighthouse*, *Cipher Station 9*, *Echoes of Vael*) from a collection of thirteen short walkthrough notes. Everything runs locally with [Ollama](https://ollama.com).

## How it works

Each note is embedded with `embeddinggemma` (using its document and query prefixes) and stored in a NumPy array. For a question, the three most similar notes are retrieved by cosine similarity and given to `llama3.2`, which is asked to answer only from these notes, cite them, and say "I don't know" when the answer is missing. The notebook then evaluates the system on 12 test questions, analyses a failure case, and tests two fixes (a similarity threshold and a stricter prompt).

## Results

On the ten answerable questions, the right note was ranked first every time (10/10). Generation was less reliable: one answer consisted only of a citation, two were partial, and the model sometimes accepted a false premise in the question (for example asking for a secret ending that is not documented). Similarity scores could not separate answerable from unanswerable questions (the ranges overlap), so a score threshold is not a usable safeguard on this collection. The full analysis is in the notebook.

## Setup

1. Install [Ollama](https://ollama.com) and pull the two models:

   ```
   ollama pull embeddinggemma
   ollama pull llama3.2
   ```

2. Create a virtual environment and install the dependencies (Windows PowerShell shown; on macOS/Linux use `python3 -m venv .venv` and `source .venv/bin/activate`):

   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Make sure the Ollama server is running, open `rag_assistant.ipynb`, select the `.venv` kernel and run all cells.

## Files

`rag_assistant.ipynb` is the notebook (approach, results, failure analysis). `requirements.txt` lists the Python dependencies.

## Notes

The documents are fictional and written for this project. The chat model can be changed with the `LLM_MODEL` variable in the notebook, but results (especially the failure cases) depend on the model used.

