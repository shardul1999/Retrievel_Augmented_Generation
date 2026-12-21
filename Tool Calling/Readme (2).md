**Notebook 2: Tool calling, in brief**

**Purple:** the model decides. **Green:** my code acts.

```mermaid
flowchart TD
    subgraph S["Setup"]
        A["Start Ollama and download 2 models"] --> B["Embed the 5 SOPs and build retrieve()"]
    end
    subgraph T["Tool calling"]
        C["Wrap retrieve() as the search_sops tool"] --> D["Call 1: question + tool list"]
        D --> E["Model replies with a tool request, not an answer"]
        E --> F["My code runs search_sops and adds the results to the conversation"]
        F --> G["Call 2: whole conversation sent again"]
        G --> H["Model answers from the results"]
    end
    subgraph X["Fixing the answer"]
        I["Problem: made-up claims not in any SOP"] --> J["Fix: repeat calls 1 and 2 with a system message: use only the results and cite"]
        J --> K["Made-up claims gone"]
    end
    B --> C
    H --> I

    classDef model fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef code fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    class E,H model
    class C,D,F,G code
```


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
