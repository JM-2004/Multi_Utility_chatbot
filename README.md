# Multi-Utility AI Chatbot with RAG

A powerful conversational AI chatbot built with LangGraph, Streamlit, Groq LLM and HuggingFace that supports multiple tools including web search, stock prices, calculator, and PDF document analysis through Retrieval-Augmented Generation (RAG).

## ✨ Features

- **💬 Conversational AI**: Powered by Llama 3.1 via Groq API
- **📄 PDF Analysis**: Upload and chat with your PDF documents using RAG
- **🔍 Web Search**: Real-time web search using Tavily API
- **📈 Stock Prices**: Get current stock market data via Alpha Vantage
- **🧮 Calculator**: Perform arithmetic operations (user defined tool)
- **🧵 Multi-threaded Chats**: Manage multiple conversation threads
- **💾 Persistent Memory**: SQLite-based conversation history
- **🎨 Interactive UI**: Clean Streamlit interface with streaming responses
- **👀 Observability**: Used langsmith to observe system's internal state by examining external outputs like **time,latency,tokens,response,metadata**

## 🏗️ Architecture
<img width="216" height="249" alt="output" src="https://github.com/user-attachments/assets/3c4d03fa-7b39-4d5b-b2f8-d9c67ec05b9d" />


**Key Components:**
- **chat_node**: Main LLM processing node with tool-calling capabilities
- **tools node**: Executes selected tools (search, calculator, stock, RAG)
- **checkpointer**: SQLite-based state persistence across sessions
- **FAISS vector store**: Efficient similarity search for PDF content


## 💡 Example Queries

| Tool | Image |
|------|--------|
| 📄 PDF Analysis | <img width="709" height="346" alt="Screenshot 2025-12-04 123815" src="https://github.com/user-attachments/assets/e14ead77-38c3-46f3-94ed-c04547e1149f" /> |
| 🔍 Web Search | <img width="725" height="228" alt="Screenshot 2025-12-04 123825" src="https://github.com/user-attachments/assets/8553660c-34ab-43e1-94a8-501d45945110" /> |
| 📈 Stock Prices | <img width="752" height="200" alt="Screenshot 2025-12-04 123904" src="https://github.com/user-attachments/assets/48111c22-fb17-4232-a83a-2c2c4df1bc57" /> |



## 📁 Project Structure

```
multi-utility-chatbot/
│
├── backend.py              # LangGraph workflow, tools, and RAG logic
├── frontend.py             # Streamlit UI and chat interface
├── .env                    # Environment variables (not in repo)
├── .gitignore             # Git ignore file
├── requirements.txt        # Python dependencies
├── chatbot.db             # SQLite database (auto-generated)
└── README.md              # This file
```


## 🔧 Tools Overview

| Tool | Description | API Required |
|------|-------------|--------------|
| `search_tool` | Web search for current information | Tavily API |
| `get_stock_price` | Fetch real-time stock prices | Alpha Vantage API |
| `calculator` | Basic arithmetic operations | None |
| `rag_tool` | Query uploaded PDF documents | None |


## Acknowledgments

- [LangChain](https://langchain.com/) - Framework for LLM applications
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful multi-actor applications
- [Streamlit](https://streamlit.io/) - Fast web app framework
- [Groq](https://groq.com/) - Fast LLM inference
- [HuggingFace](https://huggingface.co/) - Embeddings and models


---
