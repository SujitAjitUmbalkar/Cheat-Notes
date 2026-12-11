
# **Part 1: Most asked Spring AI interview questions**

## **Level 1 – Spring AI fundamentals**

**1. What is Spring AI?**

Spring AI is a framework that integrates AI capabilities into Java and Spring Boot applications.

It provides abstractions for:

- Communicating with LLMs.
- Generating embeddings.
- Implementing RAG.
- Vector database integration.
- Tool calling.
- Structured AI responses.

**2. Why do we use Spring AI instead of directly calling AI APIs?**

Without Spring AI, we need to manage API requests, responses, serialization and provider-specific integrations ourselves.

Spring AI provides standard abstractions, making integration easier and allowing us to switch between supported AI providers with less application-level code changes.

**3. What is an LLM?**

LLM stands for Large Language Model.

It is an AI model trained on large amounts of text data to understand and generate human-like language.

Examples:

- GPT
- Gemini
- Claude
- Llama
- Qwen

**4. What is the difference between AI, ML, Generative AI and LLM?**

| Term          | Meaning                               |
| ------------- | ------------------------------------- |
| AI            | Machines performing intelligent tasks |
| ML            | Systems learning patterns from data   |
| Generative AI | AI that generates new content         |
| LLM           | Language-focused generative AI model  |

**5. What is ChatModel in Spring AI?**

`ChatModel` is an abstraction used to communicate with chat-based AI models.

It accepts a prompt and returns an AI-generated response.

**6. What is ChatClient?**

`ChatClient` provides a fluent API to interact with chat models.

It makes it easier to construct prompts, provide user messages, configure options and retrieve responses.

Example:

```
String response = chatClient.prompt()
    .user("Explain Java microservices")
    .call()
    .content();
```

**7. Difference between ChatModel and ChatClient?**

| ChatModel                     | ChatClient                     |
| ----------------------------- | ------------------------------ |
| Lower-level abstraction       | Higher-level fluent API        |
| Direct model interaction      | Convenient prompt construction |
| More control over model calls | Easier application development |

**8. What is Prompt Engineering?**

Prompt engineering means designing instructions and input messages to get better responses from an LLM.

For example:

```
You are a Java backend expert.

Explain Spring Boot Security
with a practical example.
```

**9. What is the difference between SystemMessage and UserMessage?**

- `SystemMessage`: Defines the AI's role, behavior and instructions.
- `UserMessage`: Contains the actual user question or request.

**10. What is Temperature in an LLM?**

Temperature controls the randomness of generated responses.

- Low temperature: More predictable responses.
- High temperature: More varied and creative responses.

**11. What is a Token?**

A token is a unit of text processed by an LLM.

A token can represent a word, part of a word, punctuation or other text.

**12. What is a Context Window?**

The context window is the maximum amount of input and conversation information a model can process in a single interaction.

**13. What is a Multimodal LLM?**

A multimodal LLM can process or generate multiple types of data, such as:

- Text
- Images
- Audio
- Video

## **Level 2 – Embeddings and Vector Databases**

**14. What are embeddings?**

Embeddings are numerical representations of text, images or other data.

They capture semantic meaning and allow us to compare how similar two pieces of information are.

Example:

```
"Java developer"
"Backend programmer"
```

These sentences have similar meanings, so their embeddings may be close in vector space.

**15. What is an EmbeddingModel?**

In Spring AI, `EmbeddingModel` provides an abstraction for converting input text into numerical vectors.

Example:

```
float[] vector = embeddingModel.embed(
    "Spring Boot is a Java framework"
);
```

**16. What is a Vector Database?**

A vector database stores and searches vector embeddings efficiently.

It is commonly used for semantic search and RAG applications.

Examples:

- Qdrant
- Pinecone
- Milvus
- Weaviate

**17. Why do we need a Vector Database?**

Traditional databases primarily search structured data using exact values and conditions.

Vector databases help find semantically similar content even when the exact words do not match.

**18. What is Similarity Search?**

Similarity search finds vectors that are closest to a given query vector.

For example:

User asks:

"What is Java inheritance?"

The system can retrieve documents about:

- Parent and child classes.
- Extending classes.
- Method overriding.

Even if the exact query words aren't present.

**19. What is Cosine Similarity?**

Cosine similarity measures the similarity between two vectors based on the angle between them.

\\[ \text{Cosine Similarity} = \frac{A \cdot B}{\\|A\\|\\|B\\|} \\]

**20. What is VectorStore in Spring AI?**

`VectorStore` is an abstraction that provides operations for storing, searching and retrieving documents using vector embeddings.

Example:

```
vectorStore.add(documents);

List<Document> results =
    vectorStore.similaritySearch("Java Spring Boot");
```

**21. Difference between EmbeddingModel and VectorStore?**

| EmbeddingModel             | VectorStore                  |
| -------------------------- | ---------------------------- |
| Converts text into vectors | Stores and retrieves vectors |
| Generates embeddings       | Performs similarity search   |
| Model abstraction          | Database abstraction         |

**22. What is Metadata in a Vector Database?**

Metadata is additional information stored alongside documents.

Example:

```
{
  "content": "Spring Boot introduction",
  "metadata": {
    "author": "John",
    "category": "Java",
    "source": "spring-notes.pdf"
  }
}
```

Metadata helps filter search results.

## **Level 3 – RAG (Retrieval-Augmented Generation)**

Very important

**23. What is RAG?**

RAG stands for Retrieval-Augmented Generation.

It is a technique in which an LLM retrieves relevant external information before generating an answer.

Instead of depending only on its training knowledge, the model receives additional relevant context.

**24. Why do we need RAG?**

- To answer questions using private documents.
- To use company-specific information.
- To reduce hallucinations.
- To provide context from updated data.
- To build knowledge-based chatbots.

**25. Explain the complete RAG workflow.**

[Fine-Grained Authorization for RAG: Why FGA Is Non-Negotiable | miniOrange](https://images.openai.com/static-rsc-4/EGCvyLHQNLicviQ_8ZlJEpSdir1v9IlEnjsQDUSnbOah4BLwdoeUeJ0RiJMEqmuM_1bDkj8j5qIUprEuth3WH_iwKcFVXBx-FBrltHCqiBR7y7r87NIXLc-Vye9sU3mq6gVrYZ5YQgQQWKAJvrBlrS8-viNBctOHRpTbzDbVTo8?purpose=inline)

[miniorange.com](https://www.miniorange.com/blog/fine-grained-access-control-for-ai-agents/?utm_source=chatgpt.com)

1. Load documents.
2. Split documents into chunks.
3. Generate embeddings for chunks.
4. Store embeddings in a vector database.
5. Receive a user query.
6. Generate an embedding for the query.
7. Retrieve similar documents.
8. Add retrieved content to the prompt.
9. Send the prompt to the LLM.
10. Return the generated answer.

**26. What is Document Chunking?**

Chunking means dividing large documents into smaller pieces.

For example, a 100-page PDF can be split into smaller text chunks.

Why?

- Better retrieval.
- Reduced token consumption.
- More relevant context.
- Easier processing.

**27. What is Chunk Overlap?**

Chunk overlap means repeating some text between consecutive chunks.

Example:

```
Chunk 1: A B C D E
Chunk 2:       D E F G H
```

It preserves context between chunks.

**28. What is Retrieval?**

Retrieval is the process of searching for relevant information from a knowledge source based on a user's query.

**29. What is Hallucination in AI?**

Hallucination occurs when an AI model generates information that sounds correct but is factually incorrect or unsupported.

RAG can reduce hallucinations by providing relevant context, but it cannot guarantee their elimination.

**30. Difference between RAG and Fine-tuning?**

| RAG                                    | Fine-tuning                             |
| -------------------------------------- | --------------------------------------- |
| Retrieves external information         | Updates model behavior through training |
| Knowledge can be updated in a database | Requires additional training            |
| Useful for private knowledge           | Useful for specialized behavior         |
| Does not retrain the model             | Changes model parameters                |

**31. What is a Retriever?**

A Retriever retrieves relevant documents from a knowledge source.

In Spring AI, a vector store can be used to create a retriever.

**32. What is a PromptTemplate?**

It allows us to create reusable prompts containing dynamic variables.

Example:

```
You are a Java expert.

Answer using this context:
{context}

Question:
{question}
```

**33. What is the difference between Semantic Search and Keyword Search?**

- Keyword search matches exact words or terms.
- Semantic search finds information based on meaning.

**34. What is a Reranker?**

A reranker reorders retrieved documents according to their relevance to the query.

It can improve the quality of the context passed to the LLM.

## **Level 4 – Advanced Spring AI concepts**

**35. What is Tool Calling (Function Calling)?**

Tool calling allows an LLM to request execution of an external function or application operation.

Example:

User: "What is the weather in Pune?"

The AI can decide to call a weather API, receive the result and generate a response.

Important: The LLM generally decides which tool to request; your application executes the actual operation.

**36. What is the difference between Tool Calling and RAG?**

| Tool Calling                | RAG                                |
| --------------------------- | ---------------------------------- |
| Executes external functions | Retrieves relevant information     |
| Can interact with APIs      | Searches knowledge sources         |
| Useful for actions          | Useful for knowledge-based answers |

**37. What is Structured Output?**

Structured output means asking an LLM to return information in a predefined format, such as JSON or a Java object.

Example:

```
{
  "name": "John",
  "role": "Java Developer",
  "experience": 2
}
```

Spring AI supports mapping model responses to Java types.

**38. What is Chat Memory?**

Chat memory maintains relevant conversation history so that the AI can understand previous messages.

Example:

User: My name is John.

User: What is my name?

The AI can answer John if the previous information is available in its conversation context.

**39. Difference between Chat Memory and RAG?**

- Chat Memory: Maintains conversational context.
- RAG: Retrieves information from an external knowledge source.

**40. What is Advisor in Spring AI?**

Advisors intercept and enhance the request-response flow of ChatClient.

They can be used for:

- Chat memory.
- RAG.
- Logging.
- Request modification.
- Response processing.

**41. What is a Streaming Response?**

Instead of waiting for the complete response, streaming delivers generated content incrementally.

Useful for chatbot applications where users should see responses as they are generated.

**42. What is the difference between call() and stream() in ChatClient?**

- `call()`: Retrieves a completed response.
- `stream()`: Provides a streaming response.

Example:

```
String response = chatClient.prompt()
        .user("Explain Spring AI")
        .call()
        .content();
```

Streaming:

```
Flux<String> response = chatClient.prompt()
        .user("Explain Spring AI")
        .stream()
        .content();
```

**43. What is a VectorStoreDocumentRetriever?**

It is a retrieval component that uses a vector store to find relevant documents for a query.

**44. What is Multimodal AI in Spring AI?**

It refers to interacting with models that can process multiple input types, such as text and images, depending on model support.

**45. What is Model Context Protocol (MCP)?**

MCP is an open protocol that allows AI applications to interact with external tools and data sources through a standardized interface.

For example, an AI application can connect to an MCP server that exposes database search or file access tools.

**46. What is an AI Agent?**

An AI agent is a system that uses an LLM to decide and execute steps to achieve a goal.

It may:

- Understand a request.
- Select tools.
- Execute operations.
- Observe results.
- Decide the next step.

**47. How do you handle errors from an AI provider?**

Common approaches:

- Exception handling.
- Retry mechanisms.
- Timeouts.
- Fallback models.
- Rate-limit handling.
- Logging and monitoring.

**48. How do you secure an AI application?**

- Never expose API keys.
- Validate user input.
- Restrict tool permissions.
- Prevent unauthorized document retrieval.
- Apply access control to retrieved data.
- Protect against prompt injection.
- Avoid exposing confidential information in logs.

**49. How do you improve RAG performance?**

- Improve chunking strategy.
- Use good embedding models.
- Apply metadata filters.
- Use hybrid search.
- Add reranking.
- Optimize top-K retrieval.
- Remove duplicate and irrelevant documents.
- Evaluate retrieval quality.

**50. How would you design a production-ready AI chatbot?**

I would use:

- Spring Boot for backend APIs.
- Spring AI for model integration.
- An LLM provider for generation.
- Qdrant for vector storage.
- Embedding models for semantic search.
- RAG for private knowledge.
- Chat memory for conversational context.
- Spring Security for authentication and authorization.
- Redis for caching where appropriate.
- Docker and Kubernetes for deployment.
- Monitoring, logging and exception handling.

# **Part 2: Practical Spring AI coding tasks**

These are particularly important. An interviewer may ask you to implement one of these instead of asking 50 theoretical questions.

Must practice

## **Beginner-level tasks**

**Task 1 – Build a simple AI chatbot**

Difficulty: Easy

Requirements:

- Create a Spring Boot project.
- Configure an AI model.
- Inject ChatClient.
- Create a REST endpoint.
- Accept a user question.
- Return the AI response.

Expected endpoint:

```
POST /api/chat
```

```
{
  "question": "Explain Java inheritance"
}
```

**Expected concepts:** ChatClient, REST API, dependency injection, configuration.

**Task 2 – Implement a system prompt**

Create an AI assistant that always behaves like a Java interviewer.

Requirements:

- Set a system message.
- Accept user questions.
- Return answers in interview format.
- Include examples in responses.

**Expected concepts:** SystemMessage, UserMessage, Prompt.

**Task 3 – Implement streaming responses**

Create an endpoint that returns AI-generated text incrementally.

**Expected concepts:** Flux, Reactive Programming, ChatClient.stream().

**Task 4 – Generate structured JSON responses**

Create an API that accepts a job description and generates:

```
{
  "jobTitle": "Java Developer",
  "requiredSkills": ["Java", "Spring Boot", "SQL"],
  "experience": "2 years"
}
```

Map the output into a Java DTO.

**Expected concepts:** Structured output, DTO, JSON conversion.

## **Intermediate-level tasks**

**Task 5 – Generate embeddings**

Requirements:

- Accept text from the user.
- Inject EmbeddingModel.
- Generate its vector representation.
- Return the embedding dimension and vector information.

**Expected concepts:** EmbeddingModel, vector representation.

**Task 6 – Integrate Qdrant Vector Database**

Requirements:

- Run Qdrant using Docker.
- Configure Spring AI.
- Create a VectorStore.
- Insert documents.
- Perform similarity search.

**Expected concepts:** Qdrant, VectorStore, Document, embeddings.

**Task 7 – Build a PDF question-answering application (RAG)**

[What is a Vector Database? Essential Guide for GenAI Developers](https://images.openai.com/static-rsc-4/QsI9v0agV3kw3yj4VD6cOLujOjf_o2E76xc0HFHWKi_DdlOMXSpzyWe6FtsVuTXezWWIz9tJZs1MJ_swuUgNRSWi_ZjbbzOkWyUmoe19I4tSAADQZjM6pmA92s_xNwn6pfECQPt4HJ4zHoBpGztakyd5EVNr96h4WeuO6q0FFqQ?purpose=inline)

[psitrontech.com](https://psitrontech.com/blog/vector-store-for-generative-ai?utm_source=chatgpt.com)

Requirements:

1. Upload a PDF.
2. Extract its content.
3. Split it into chunks.
4. Generate embeddings.
5. Store them in Qdrant.
6. Accept questions about the PDF.
7. Retrieve relevant chunks.
8. Generate answers using the retrieved context.

**Expected concepts:** PDF readers, Document, TokenTextSplitter, EmbeddingModel, VectorStore, RAG.

**Task 8 – Implement Chat Memory**

Build a chatbot that remembers previous conversations.

Example:

```
User: My name is Rahul.
AI: Nice to meet you, Rahul.

User: What is my name?
AI: Your name is Rahul.
```

**Expected concepts:** ChatMemory, conversation IDs, memory advisors.

**Task 9 – Implement metadata filtering**

Store documents with metadata:

```
{
  "category": "Java",
  "level": "Advanced"
}
```

Search only documents belonging to the Java category.

**Expected concepts:** FilterExpression, metadata, similarity search.

**Task 10 – Implement Tool Calling**

Create an AI assistant that can call your Java methods.

Example:

```
public double calculate(
    double a,
    double b
) {
    return a + b;
}
```

User: "Calculate 100 + 200."

The AI should use the calculator tool and return 300.

**Expected concepts:** @Tool, tool execution, ChatClient.

## **Advanced-level tasks**

**Task 11 – Build a multi-tool AI assistant**

Give your assistant three tools:

- Calculator.
- Weather API.
- Database search.

It should select the appropriate tool based on the user's request.

**Expected concepts:** Tool calling, tool selection, API integration.

**Task 12 – Build a RAG chatbot with source references**

Requirements:

- Upload multiple PDFs.
- Retrieve relevant chunks.
- Generate answers.
- Return source document names.
- Return page references where available.

**Expected concepts:** RAG, metadata, retrieval, source attribution.

**Task 13 – Implement hybrid search**

Combine:

- Keyword-based search.
- Vector-based semantic search.

Merge the results and retrieve the most relevant documents.

**Expected concepts:** Semantic search, keyword search, hybrid retrieval.

**Task 14 – Implement AI fallback**

Configure a primary AI model and a fallback model.

If the primary provider fails, handle the failure and attempt the fallback.

**Expected concepts:** Exception handling, retry, resilience, provider configuration.

**Task 15 – Build a production-ready AI service**

Implement:

- JWT authentication.
- User-specific document access.
- RAG.
- Chat memory.
- Tool calling.
- Rate limiting.
- Logging.
- Docker deployment.

**Expected concepts:** Spring Security, Spring AI, Redis, Qdrant, Docker.

# **Part 3: Scenario-based interview questions**

These questions test whether you understand how to build actual AI applications.

| Interview question                                            | What your answer should cover                                   |
| ------------------------------------------------------------- | --------------------------------------------------------------- |
| How would you build a chatbot for company documents?          | RAG, PDF ingestion, Qdrant                                      |
| How would you prevent AI from answering unrelated questions?  | Context restrictions, prompt instructions, relevance thresholds |
| How would you handle 10,000 PDF documents?                    | Batch ingestion, chunking, indexing, metadata                   |
| How would you reduce LLM API costs?                           | Caching, smaller models, token optimization                     |
| How would you handle slow AI responses?                       | Streaming, timeouts, asynchronous processing                    |
| How would you prevent users accessing other users' documents? | Authentication, authorization, metadata filters                 |
| How would you update your knowledge base?                     | Re-ingestion, update/delete documents and embeddings            |
| How would you evaluate RAG quality?                           | Retrieval relevance, answer correctness, evaluation datasets    |
| What if Qdrant is unavailable?                                | Exception handling, retries, graceful failure                   |
| What if the LLM produces incorrect answers?                   | Grounding, validation, source references, evaluation            |

# **Part 4: Important Spring AI classes to remember**

These are the classes and abstractions you should be able to explain during an interview.

| Class / Interface          | Purpose                                  |
| -------------------------- | ---------------------------------------- |
| `ChatClient`               | Fluent interaction with LLM              |
| `ChatModel`                | Chat model abstraction                   |
| `EmbeddingModel`           | Generates embeddings                     |
| `VectorStore`              | Stores and searches vectors              |
| `Document`                 | Represents document content and metadata |
| `ChatMemory`               | Maintains conversation history           |
| `Prompt`                   | Represents model input                   |
| `SystemMessage`            | Defines AI instructions                  |
| `UserMessage`              | Represents user input                    |
| `TokenTextSplitter`        | Splits content into chunks               |
| `QuestionAnswerAdvisor`    | Adds retrieval-based Q&A functionality   |
| `MessageChatMemoryAdvisor` | Adds conversation memory                 |
| `ChatResponse`             | Represents a chat model response         |

*Note: Spring AI APIs evolve between releases. Learn the concepts and verify exact method signatures against the version used in your project.*

# **Part 5: Your practical preparation priority**

Considering your existing Spring Boot and Qdrant experience, I would prioritize these tasks rather than spending equal time on everything.

## **Spring AI practical checklist**

**Your preparation progress**

# **0/10**

Simple ChatClient REST API

30 min

System prompt and prompt templates

30 min

EmbeddingModel implementation

45 min

Qdrant integration and similarity search

1 hour

Complete PDF RAG application

2 hours

Chat memory implementation

1 hour

Tool calling with @Tool

1 hour

Structured output to Java DTO

45 min

Streaming API using Flux

45 min

RAG metadata filtering and source references

1 hour

Reset checklist

# **Part 6: Questions you must be able to answer without hesitation**

Before attending an interview, make sure you can explain these 10 topics on a whiteboard:

1. Explain Spring AI architecture.
2. Explain ChatClient vs ChatModel.
3. Explain how embeddings are generated.
4. Explain why we need Qdrant.
5. Explain the complete RAG workflow.
6. Explain chunking and chunk overlap.
7. Explain Chat Memory vs RAG.
8. Explain Tool Calling with a Java example.
9. Explain how you would build a PDF chatbot.
10. Explain how you would deploy and secure an AI application.

## **My recommendation**

Don't just memorize 50 answers. Interviewers can easily identify someone who knows definitions but cannot implement anything.

You already have experience with:

- Spring Boot.
- Ollama.
- Qdrant.
- ChatClient.
- EmbeddingModel.
- RAG fundamentals.

Your next goal should be to become independently capable of building an AI backend without following a tutorial.

**One particularly important project to master:** Build a multi-user PDF RAG chatbot with Qdrant, conversation memory, source references and tool calling.

That single project gives you opportunities to demonstrate most of the important Spring AI concepts in a real interview.
