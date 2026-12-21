# Learning AI Engineering: RAG and Tool Calling over Manufacturing SOPs

Notebooks built from scratch with open models while learning AI engineering. They use five sample company rules (SOPs), with no RAG or agent framework.

## What I learned

**Notebook 1: LLM basics and RAG**
- **Temperature** controls randomness. At 0, answers barely change between runs.
- **System messages** change how the model answers, but not whether its facts are right.
- **Structured output** (Pydantic) makes the model fill in a form my code can use. `Literal` restricts a field to allowed values.
- **Better prompts have limits.** A small model can't add knowledge that isn't in the input.
- **Embeddings** turn text into numbers, so a question and an SOP can be compared by meaning, not by matching words.
- **Cosine similarity** scores how close two texts are. A **cut-off** drops weak matches, but not every irrelevant one.
- **RAG** finds the relevant documents and adds them to the prompt, so the model answers from them and cites its source.
- **Evaluation:** testing with questions whose answers I already know shows where the search fails.

**Notebook 2: Tool calling**
- **The model only asks. My code runs the tool.** Call 1 returned a request, not an answer.
- **The model chooses a tool from its description.** It never sees the code inside.
- **The model remembers nothing between calls,** so the app sends the full history every time.
- **This is agentic RAG:** the model decides when to search.
- **Having the right documents doesn't stop hallucination.** Without instructions, the model invented claims no SOP makes.
- **A system message reduces this, but a small model doesn't follow every instruction.**

## How it works

**Notebook 1: Mini RAG**
1. **Index:** each SOP is turned into an embedding
2. **Retrieve:** the question is compared with every SOP using cosine similarity, keeping up to 2 that score 0.5 or more
3. **Generate:** the LLM answers using only those SOPs and cites them

If nothing passes the cut-off, the LLM is never called.

**Notebook 2: Tool calling** (`02_tool_calling.ipynb`)
1. **Call 1:** my code sends the question and a tool, `search_sops`, which wraps the retrieval from notebook 1
2. **Tool request:** the model replies with no text, only a request to run `search_sops` with its own search words
3. **Run the tool:** my code runs the search and adds the results to the conversation
4. **Call 2:** my code sends the full history, and the model answers from the results

## Results

**Retrieval passed 8 of 9 test questions.** The failure was useful: "What temperature should the warehouse be kept at?" matched two SOPs that sound related but don't have the answer. The LLM still said "I don't know", because the prompt limits it to the given context. A similarity cut-off alone is not enough.

**Tool calling worked from start to finish,** but without a system message the model claimed that cleaning the line helps prevent overheating and that operators should take breaks to cool down. Neither is in any SOP. With a system message, the answer stuck to the SOPs and cited them, but still included an irrelevant SOP and softened "must stop production" to "recommended".

## Limitations

Five one-line sample SOPs, nine retrieval tests and one tool calling question: enough to show the ideas, not to prove accuracy.

## Stack

Python, Ollama (`llama3.2:3b`, `nomic-embed-text`), NumPy, Pydantic

## Run it

Open a notebook in Google Colab and run all cells. No API key needed.
