
# **Additional Generative AI Concepts – Future Reference Notes**

## **1. Prompt Engineering**

Prompt Engineering is the process of writing effective instructions to get the desired output from an AI model.

Different prompts can produce different responses from the same model.

**Types of Prompting:**

**Zero-Shot Prompting**

- Asking the model to perform a task without providing examples.
- Example: "Explain Java inheritance."

**Few-Shot Prompting**

\- Providing a few examples so the model understands the expected output.

Example:

```
Input: 2
Output: Even

Input: 5
Output: Odd

Input: 8
Output:
```

**Role Prompting**

\- Assigning a specific role to the AI.

Example: "Act as an experienced Java developer."

**मराठी:** AI ला योग्य instructions देऊन अपेक्षित उत्तर मिळवणे म्हणजे Prompt Engineering.

## **2. System Prompt vs User Prompt**

**System Prompt**

- Defines the overall behavior and rules of the AI.
- Usually configured by the application developer.

**User Prompt**

\- Contains the actual question or instruction given by the user.

Example:

System Prompt:

```
You are a Java programming assistant.
Always explain concepts with practical examples.
```

User Prompt:

```
Explain multithreading in Java.
```

The model uses both instructions to generate its response.

## **3. Hallucination**

Hallucination occurs when an AI model generates incorrect or misleading information but presents it confidently.

**Example:**

You ask:

"Does Java have a built-in method called calculateSalary()?"

AI might generate an incorrect explanation suggesting that such a standard method exists.

**Why does it happen?**

- The model predicts likely responses rather than verifying every fact.
- Insufficient information.
- Ambiguous prompts.
- Incorrect or incomplete context.

**How to reduce it?**

- Use RAG with reliable information.
- Provide clear instructions.
- Validate important outputs.
- Ask the model to acknowledge missing information.

**मराठी:** AI आत्मविश्वासाने चुकीचं उत्तर देऊ शकतो. यालाच Hallucination म्हणतात.

## **4. Important RAG Internal Concepts**

You already know the RAG architecture. These are additional terms you'll encounter when implementing it.

**A. Chunking**

Dividing a large document into smaller text sections.

Example: A 100-page PDF is divided into smaller chunks before generating embeddings.

Why?

- Easier retrieval.
- Better context management.
- Avoids sending unnecessary information to the LLM.

**B. Chunk Overlap**

Keeping some common text between consecutive chunks.

Example:

- Chunk 1: Lines 1–100
- Chunk 2: Lines 90–190

The common 10 lines help preserve context.

**C. Similarity Search**

Finding information that has a similar meaning to the user's query.

Example:

Query: "How to create REST APIs?"

Stored information: "Building web services using Spring Boot."

Even though the words differ, their meanings are related.

**D. Top-K Retrieval**

Retrieving the K most relevant results from a database.

Example: If K = 3, the system retrieves the three most relevant chunks.

**E. Reranking**

Reordering retrieved results based on their relevance to the user's query.

Example:

1. Retrieve 10 chunks.
2. Rerank them.
3. Send the most relevant chunks to the LLM.

**F. Metadata Filtering**

Filtering documents using additional information stored with them.

Example:

| Document     | Metadata           |
| ------------ | ------------------ |
| Java notes   | Category: Java     |
| Spring notes | Category: Spring   |
| SQL notes    | Category: Database |

A Java query can use the Java category as a filter.

**G. Hybrid Search**

Combines two search techniques:

- Keyword Search: Finds matching words.
- Semantic Search: Finds matching meanings using embeddings.

Useful when exact technical terms and semantic meaning both matter.

**मराठी:** हे concepts RAG मध्ये कोणती माहिती retrieve करायची हे अधिक चांगल्या प्रकारे ठरवण्यासाठी वापरले जातात.

## **5. RAG vs Fine-tuning**

Both techniques help adapt an AI application, but their working is different.

| RAG                                         | Fine-tuning                                           |
| ------------------------------------------- | ----------------------------------------------------- |
| Retrieves external information.             | Further trains an existing model.                     |
| Provides additional context.                | Updates model weights.                                |
| Useful for frequently changing information. | Useful for adapting model behavior.                   |
| Can update knowledge by updating documents. | Requires further training to change learned behavior. |

**Example:**

You want to build a company chatbot.

- RAG: Store company policies in a vector database and retrieve relevant policies when users ask questions.
- Fine-tuning: Train an existing model further using examples of your preferred response style.

**Can we use both?** Yes.

## **6. Structured Output**

Structured Output means generating responses in a predefined format, such as JSON.

**Why is it important for backend developers?**

Java applications generally work with structured data such as DTOs and objects.

Example:

User asks:

"Extract employee details."

Expected AI response:

```
{
  "name": "Rahul",
  "age": 25,
  "department": "IT"
}
```

Your Java application can map this JSON to a DTO.

**Benefits:**

- Predictable response format.
- Easier integration with REST APIs.
- Easier data processing.

Remember: Always validate the generated JSON and its values.

**मराठी:** AI चं उत्तर ठरावीक JSON format मध्ये मिळवणे म्हणजे Structured Output.

## **7. Function Calling / Tool Calling**

Function Calling allows an LLM to request the execution of external functions.

The LLM decides which function is needed, but your application executes it.

**Example: Banking Application**

User: "What is my account balance?"

Workflow:

**User**

What is my account balance?

**LLM**

Requests `getAccountBalance()`

**Java Backend**

Executes function after authorization checks.

**LLM**

Formats the returned balance into a response.

**Important:**

- LLM doesn't directly execute your Java methods.
- Your backend executes the requested function.
- Your application must validate inputs and permissions.

**मराठी:** AI स्वतः database मध्ये जाऊन काम करत नाही. तो कोणतं function call करायचं ते सांगतो आणि backend ते execute करतो.

## **8. AI Agents**

An AI Agent is a system that uses an LLM to decide and execute actions to achieve a particular goal.

Unlike a basic chatbot, an agent can interact with external tools.

**Example:**

User: "Find the cheapest laptop under ₹60,000."

An agent can:

1. Search available laptops.
2. Collect their prices.
3. Compare specifications.
4. Rank suitable options.
5. Return recommendations.

**Main components:**

| Component   | Purpose                     |
| ----------- | --------------------------- |
| LLM         | Makes decisions             |
| Tools       | Performs external actions   |
| Memory      | Stores relevant information |
| Planning    | Breaks tasks into steps     |
| Observation | Checks action results       |

**Agent vs Chatbot**

- Chatbot: Primarily responds to user messages.
- Agent: Can use tools and perform multiple actions to achieve a goal.

**मराठी:** फक्त उत्तर देण्याऐवजी स्वतः tools वापरून task पूर्ण करण्याचा प्रयत्न करणारी AI system म्हणजे Agent.

## **9. Multimodal AI**

Multimodal AI refers to models that can process or generate multiple types of information.

| Modality | Example                       |
| -------- | ----------------------------- |
| Text     | Answering questions           |
| Image    | Understanding uploaded images |
| Audio    | Speech recognition            |
| Video    | Understanding video content   |
| Code     | Generating programming code   |

Example:

You upload an image of a Java error and ask AI to explain it.

The model processes the image and generates a textual response.

## **10. AI Guardrails**

Guardrails are rules and validation mechanisms that help control AI behavior.

They help prevent unwanted, unsafe or invalid outputs.

**Examples:**

- Preventing inappropriate responses.
- Restricting AI to a particular domain.
- Validating generated JSON.
- Preventing unauthorized tool execution.
- Detecting malicious prompts.

Example:

You build a banking chatbot.

You don't want it to reveal another customer's private account information.

Guardrails and backend authorization help enforce these restrictions.

**Important:** A prompt instruction alone is not a security boundary. Sensitive operations must be protected by backend validation and authorization.

## **11. Streaming Responses**

Normally, an application may wait until the complete AI response is generated before displaying it.

Streaming sends the generated response progressively, instead of waiting for the entire response.

Example:

Without streaming:

`[Wait...] → Complete response`

With streaming:

`Hello → How → can → I → help → you?`

**Benefits:**

- Faster perceived response.
- Better user experience.
- Useful for chat applications.

Common technologies:

- Server-Sent Events (SSE).
- WebSockets.

You already have SSE mentioned in your Lovable Clone project, so understand how it works with AI-generated responses.

## **12. AI Model Selection**

Different AI models have different capabilities, costs and response speeds.

When selecting a model, consider:

| Factor         | Meaning                                    |
| -------------- | ------------------------------------------ |
| Accuracy       | How reliable are its answers?              |
| Latency        | How quickly does it respond?               |
| Cost           | How expensive is its usage?                |
| Context Window | How much information can it process?       |
| Capability     | Does it support text, images, tools, etc.? |

Example:

For a simple FAQ chatbot, a smaller, faster model may be sufficient.

For complex code generation, a more capable model might be preferable.

# **Final revision – What to remember**

These are the additional concepts covered in these notes:

| No. | Concept                           | Priority |
| --- | --------------------------------- | -------- |
| 1   | Prompt Engineering                | High     |
| 2   | System vs User Prompt             | High     |
| 3   | Hallucination                     | High     |
| 4   | Chunking, Overlap, Top-K          | High     |
| 5   | Similarity Search, Reranking      | High     |
| 6   | Metadata Filtering, Hybrid Search | Medium   |
| 7   | RAG vs Fine-tuning                | High     |
| 8   | Structured Output                 | High     |
| 9   | Function / Tool Calling           | High     |
| 10  | AI Agents                         | Medium   |
| 11  | Multimodal AI                     | Medium   |
| 12  | Guardrails                        | High     |
| 13  | Streaming Responses               | High     |
| 14  | AI Model Selection                | Medium   |

**My advice:** These notes are enough as additional theory for now. Don't start studying every advanced AI technology. First become comfortable explaining the concepts and connecting them to your actual Spring AI project.

Your strongest interview position is being able to explain what you built, why you used each component, and how the complete request flows through your backend.
