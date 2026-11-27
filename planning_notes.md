
# Planning Notes: LangChain RAG API

## 1. System Goal

- User or role: Internal platform engineers responding to reliability incidents.
- Business problem: Engineers need quick, accurate guidance during incidents without relying on unsupported AI-generated information.
- Approved knowledge source: Internal reliability runbooks stored and retrieved through Chroma.
- Endpoint route: POST /api/ask

## 2. Manual RAG Workflow Map

- Receive question: Accept a JSON request through Flask and validate the question.
- Retrieve context: Search the vector store for relevant approved runbook documents.
- Build prompt: Combine retrieved context, instructions, and the user's question.
- Call model: Send the prepared prompt to the local Ollama model.
- Parse or format output: Extract and clean the generated answer.
- Return sources: Include source metadata and retrieval distances with the answer.
- Verify quality: Check relevance, grounding, response structure, and fallback behavior.

## 3. LangChain Component Mapping

- Prompt string maps to: ChatPromptTemplate.
- Chroma search logic maps to: Chroma and similarity_search_with_score().
- Direct model call maps to: ChatOllama.
- Function-to-function workflow maps to: LangChain Expression Language (LCEL) runnable sequence.
- Manual output cleanup maps to: StrOutputParser and response formatting helpers.
- Manual testing maps to: Chain invocation, pytest with fake dependencies, and optional local API testing.

## 4. Response Contract

- answer: The generated answer based on approved runbook context.
- sources: Source metadata, including document identifiers, titles, categories, sections, chunk IDs, and retrieval distances.
- langchain: Debug metadata describing the chain components, retrieved documents, context length, top_k, and fallback status.

## 5. Fallback Behavior

When no usable approved context is available, the system should return a safe fallback response with an empty sources list and fallback metadata. It should not invoke the model or invent an unsupported procedure. This reduces the risk of hallucinations during reliability incidents.

## 6. Verification Plan

- Confirm that invalid, blank, short, and overly long questions are rejected.
- Verify that retrieval returns scored documents and respects top_k.
- Confirm that the prompt contains the retrieved context and user question.
- Verify that the chain uses the prompt, model, and output parser in the correct order.
- Confirm that missing or unusable context triggers the fallback without calling the model.
- Verify that successful responses include answer, sources, and LangChain debug metadata.
- Confirm that service failures return structured HTTP 502 responses.
- Run the complete pytest suite and optionally test the live local workflow.

## 7. Reflection

LangChain simplifies prompt construction, model integration, vector store access, and workflow composition through reusable components. However, framework abstractions can make intermediate operations and errors harder to inspect. Developers must still understand retrieval quality, prompt design, source attribution, and fallback behavior. Debug metadata and automated testing help make the workflow easier to verify and maintain.
