# Mini RAG over Manufacturing SOPs

A small question-answering system that answers from company SOPs, cites the SOP it used, and says "I don't know" when the answer isn't there. Built from scratch with open models, without a RAG framework.

## How it works

1. **Index:** each SOP is turned into an embedding
2. **Retrieve:** the question is compared with every SOP using cosine similarity, keeping up to 2 that score 0.5 or more
3. **Generate:** the LLM answers using only those SOPs

If nothing passes the cut-off, the LLM is never called.

## Results

Retrieval passed **8 of 9** hand-written test questions.

The failure was the useful part. "What temperature should the warehouse be kept at?" matched two SOPs that sound related but don't have the answer. The LLM still replied "I don't know", because the prompt limits it to the given context. **A similarity cut-off alone is not enough.**

## Also in the notebook

- How system messages change an answer
- Structured output with Pydantic, used to triage a pipeline failure log

## Limitations

Five one-line sample SOPs and nine tests: enough to show the idea, not to prove accuracy.

## Stack

Python, Ollama (`llama3.2:3b`, `nomic-embed-text`), NumPy, Pydantic

## Run it

Open the notebook in Google Colab and run all cells. No API key needed.
