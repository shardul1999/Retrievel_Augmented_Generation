**Notebook 2: Tool calling, in brief**

**Goal:** let the model decide when to search company SOPs, instead of my code always searching first.

**Setup**
1. **Start Ollama** and download two models: one that writes answers (`llama3.2:3b`) and one that turns text into numbers (`nomic-embed-text`).
2. **Prepare the search:** turn the 5 SOPs into embeddings, and use `retrieve()` to find the closest ones to a question by cosine similarity.

**Tool calling**

3. **Make a tool:** wrap `retrieve()` in a function, `search_sops`. The model only sees its name, description and input, never the code.
4. **Call 1:** send the model the question and the tool list. The model doesn't answer. It replies with a request: "run `search_sops` with 'line gets too hot'".
5. **My code runs the tool** (between the calls). It runs the search and adds the request and the results to the conversation.
6. **Call 2:** send the whole conversation again, because the model remembers nothing. The model answers from the results.

**Fixing the answer**

7. **Problem:** with no instructions, the model made up claims that no SOP makes.
8. **Fix:** I repeated steps 4-6 with a system message: "use only the search results and cite the SOP". The made-up claims disappeared.

**Key idea:** the model asks, and my code acts.
