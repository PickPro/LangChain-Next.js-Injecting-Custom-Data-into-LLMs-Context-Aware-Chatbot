# Next.js Custom Data Chatbot (Simplified RAG)

This project demonstrates how to build a context-aware AI chatbot using **Next.js** and **LangChain.js**. It implements a simplified "Context Injection" pattern—often the first step toward full RAG—by loading local data (JSON) and passing it directly to the LLM's context window.

> **Note:** This project uses direct document loading (`JSONLoader`) to augment the LLM's knowledge. It does **not** implement vector embeddings or a vector database (e.g., Pinecone/Chroma), making it ideal for small datasets (like a resume or config file) where semantic search is not yet necessary.

## 🚀 Features

* **Context Injection:** Loads structured data from a local `states.json` file to answer specific questions the base model might not know (or to restrict answers to *only* that data).
* **LangChain Orchestration:** Uses `RunnableSequence` and `PromptTemplate` to structure the interaction between the user, the data, and the LLM.
* **Persona Engineering:** Demonstrates how to enforce specific behaviors (e.g., "Patchy the Pirate") using system prompts.
* **Chat Memory:** Uses Vercel's AI SDK to maintain conversation history, allowing for follow-up questions like "What is *its* capital?".
* **Structured Parsing:** specific output parsing using `HttpResponseOutputParser`.

## 🛠 Tech Stack

* **Framework:** Next.js 14 (App Router)
* **Orchestration:** LangChain.js
* **LLM:** OpenAI (GPT-3.5 Turbo)
* **Data Loading:** LangChain `JSONLoader` (No Vector DB required)
* **Streaming:** Vercel AI SDK

## 📂 Project Evolution

The project is broken down into 4 examples of increasing complexity:

1.  **Basic Chat:** A simple API wrapper around OpenAI.
2.  **Memory:** Adds conversation history so the bot understands context from previous turns.
3.  **Prompt Engineering:** Modifies the system prompt to change the bot's persona.
4.  **Data Augmentation (The "RAG" Concept):** Loads a JSON file containing US State data and injects it into the prompt. The model is instructed to answer **only** based on this provided text, effectively reducing hallucinations.

## ⚠️ Limitations

* **Context Window:** Because this approach loads the *entire* document into the prompt, it is limited by the LLM's context window size. It is not suitable for massive datasets (MBs or GBs of text).
* **No Semantic Search:** It relies on the LLM reading the whole file, not on vector similarity search.

## ⚡ Installation & Setup

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/gitdagray/nextjs-langchain-rag.git](https://github.com/gitdagray/nextjs-langchain-rag.git)
    ```

2.  **Install Dependencies**
    ```bash
    npm install
    ```

3.  **Set Environment Variables**
    Create `.env.local`:
    ```env
    OPENAI_API_KEY=sk-...
    ```

4.  **Run Dev Server**
    ```bash
    npm run dev
    ```

## 📖 Usage (Example 4)

1.  Navigate to the Example 4 route.
2.  Ask: *"What is the capital of Kansas?"*
    * *The bot reads the loaded JSON and answers "Topeka".*
3.  Ask: *"What is the state bird?"*
    * *If "bird" is not in your JSON file, the bot will reply that it doesn't have that information (as instructed by the prompt), proving it is grounded in your data.*

```