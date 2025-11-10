# VIBE REC

A mini recommendation system using embeddings and cosine similarity.

## Setup

1. Clone the repository.

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory with the following:
   ```
   OPENAI_API_KEY=your_openai_api_key
   PINECONE_API_KEY=your_pinecone_api_key
   ```

## Running the Notebook

To run the Jupyter notebook:
```
jupyter notebook vibe_matcher.ipynb
```

Alternatively, open `vibe_matcher.ipynb` in VS Code or any Jupyter-compatible environment and execute the cells sequentially.
