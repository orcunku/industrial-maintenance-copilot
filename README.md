# industrial-maintenance-copilot
AI assistant that answers maintenance questions from equipment manuals and logs, with cited sources.
# Industrial Maintenance Copilot

An AI assistant that reads equipment manuals and maintenance logs, then
answers technician questions in plain English — with every answer cited
to its source document.

## What it does
- Upload equipment manuals (PDF) and maintenance logs (Excel)
- Ask questions like "Why does the chiller keep overheating?"
- Get step-by-step answers with the source document and page cited
- Says "I don't know" instead of inventing answers

## Tech stack
- **Python** + **Streamlit** (web interface)
- **LangChain** + **ChromaDB** (retrieval)
- **Sentence-Transformers** (local embeddings, free)
- **Google Gemini** (answer generation, free tier)
- Classic Retrieval-Augmented Generation (RAG)

## Demo data
This demo uses synthetic data for a fictional "LZR-2000" laser cutter.
It is not affiliated with any real manufacturer.

## How to run
1. Open the notebook in Google Colab
2. Add your free Gemini API key (from aistudio.google.com)
3. Run the cells to launch the Streamlit app

## Status
Working demo / proof of concept. Validating with maintenance teams next.
