# Interview Prep: RAG and Tool Calling

Strong answers to practice aloud, plus the mistakes I made the first time.

## 1. What is RAG, and why use it?
> The app searches a set of documents for the ones relevant to the question, adds them to the prompt, and the model answers from them. Companies use it because LLMs don't know private data or anything after their knowledge cutoff. It also lets answers cite sources, reduces made-up answers, and lets you update knowledge by changing documents instead of retraining.

**Remember:** retrieval *is* the shortlisting. Private data isn't the only reason.

## 2. What is an embedding?
> A list of numbers that represents a text's meaning, created by an embedding model. Similar meanings get similar numbers. In RAG, we embed every document once, then embed the question and compare them using cosine similarity, so we find relevant documents even when they use different words.

**Remember:** the search code compares embeddings, not the LLM. My notebook used `nomic-embed-text`, with 768 numbers per text.

## 3. Why the 0.5 cut-off?
> Without it, "top 2" always returns 2 documents, even for unrelated questions. It solved this: "What's for lunch today?" returned nothing, so the LLM wasn't called. It didn't stop related-sounding documents: SOP-101 passed at 0.528 for "too hot", and the warehouse question failed my test. The cut-off should be tuned with test questions.

**Remember:** use numbers from the project.

## 4. Walk me through your tool calling code
> Ask → request → run → answer.
> 1. **Call 1:** my code sends the question and the `search_sops` tool. The model sees only its name, description and input.
> 2. **Request:** the model returns no text, only a request to run `search_sops` with "line gets too hot".
> 3. **Run:** my code runs the search and adds the request and results to the history.
> 4. **Call 2:** my code sends the whole history, because the model remembers nothing, and it answers citing SOP-102.

**Remember:** the model only asks. My code acts.

## 5. Why did the model make things up with the right SOP?
> LLMs generate plausible text rather than check facts, so my 3B model added claims that sounded reasonable but weren't in the SOP. A system message limiting it to the sources removed them. Better search and a larger model would reduce it further, and evaluation catches what's left.

**Remember:** being open isn't the cause. Closed models do this too.

## 6. Basic vs agentic RAG
> In basic RAG, the app always searches before calling the model. In agentic RAG, the model decides whether and what to search. I'd choose basic when every question needs the documents, because it's faster, cheaper and more predictable.

**Remember:** if the model requests the tool, it's agentic, even with one search.

## 7. Is the search or the model the problem?
> Test retrieval separately first, with questions whose right document I know. If it isn't retrieved, it's a search problem. If it is but the answer is wrong, it's the model or the prompt.

**Example:** the warehouse failure was a search problem. The made-up overheating claim was a model problem.
