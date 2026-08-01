# 🤖 LangChain AI Agent

A simple AI Agent built using **LangChain** and **OpenAI** that demonstrates how an LLM can automatically choose and execute Python tools to solve user queries.

---

## 📌 Overview

This project demonstrates:

- LangChain Chat Models
- Tool Calling
- AI Agents
- OpenAI Integration
- Environment Variables
- Python Functions as Tools

The AI agent receives a user query, decides which tool(s) to use, executes them, and returns the final answer.

---

## 🛠️ Tech Stack

- Python 3.11+
- LangChain
- LangChain OpenAI
- OpenAI API
- python-dotenv
- VS Code

---

## 📂 Project Structure

```
LangChain_Project/
│
├── venv/
├── .env
├── main.py
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/your-username/langchain-ai-agent.git

cd langchain-ai-agent
```

---

### 2. Create Virtual Environment

Windows

```bash
python -m venv venv
```

Mac/Linux

```bash
python3 -m venv venv
```

---

### 3. Activate Virtual Environment

Windows

```bash
venv\Scripts\activate
```

Mac/Linux

```bash
source venv/bin/activate
```

---

### 4. Upgrade pip

```bash
pip install --upgrade pip
```

---

### 5. Install Dependencies

```bash
pip install langchain langchain-openai python-dotenv
```

or

```bash
pip install -r requirements.txt
```

---

## 📦 requirements.txt

```txt
langchain
langchain-openai
python-dotenv
```

---

## 🔑 Configure API Key

Create a file named

```
.env
```

Add

```env
OPENAI_API_KEY=your_openai_api_key
```

---

## 💻 Code

```python
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain_core.tools import tool

load_dotenv()

model = init_chat_model(
    "gpt-4.1-mini",
    model_provider="openai"
)

@tool
def multiply(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b

@tool
def divide(a: float, b: float):
    """Divide two numbers."""
    if b == 0:
        return "Cannot divide by zero"
    return a / b

agent = create_agent(
    model=model,
    tools=[multiply, divide]
)

response = agent.invoke({
    "messages": [
        ("user", "What is 15 multiplied by 8 then divided by 3?")
    ]
})

print(response)
```

---

## ▶️ Run

```bash
python main.py
```

---

## 📖 How It Works

### Step 1

Load the API key from the `.env` file.

```python
load_dotenv()
```

---

### Step 2

Initialize the language model.

```python
model = init_chat_model(...)
```

---

### Step 3

Create Python tools.

```python
@tool
```

The decorator converts a normal Python function into a tool that the AI agent can use.

---

### Step 4

Create the AI Agent.

```python
agent = create_agent(...)
```

The agent combines:

- Language Model
- Tools
- Reasoning Capability

---

### Step 5

Send a prompt.

```python
agent.invoke(...)
```

The agent:

1. Understands the request
2. Chooses the correct tool(s)
3. Executes them
4. Returns the final answer

---

## 🔄 Flow Diagram

```
User
   │
   ▼
Prompt
   │
   ▼
LangChain Agent
   │
   ▼
Reasoning
   │
   ├──────────────┐
   ▼              ▼
Multiply Tool   Divide Tool
   │              │
   └──────┬───────┘
          ▼
     Final Answer
```

---

## 📚 Learning Roadmap

- LangChain Basics
- Chat Models
- Prompt Templates
- Output Parsers
- Tools
- Agents
- Memory
- LCEL (Runnable)
- Document Loaders
- Text Splitters
- Embeddings
- Vector Databases
- FAISS
- ChromaDB
- RAG
- Multi-Agent Systems
- MCP (Model Context Protocol)
- LangSmith

---

## 🎯 Future Improvements

- Calculator Agent
- Weather Agent
- SQL Agent
- PDF Chatbot
- RAG Application
- AI Coding Assistant
- Multi-Agent System
- Streamlit UI
- FastAPI Deployment

---

## 🐞 Common Errors

### Missing API Key

```
OpenAIError: Missing API Key
```

**Solution**

Add

```env
OPENAI_API_KEY=your_api_key
```

---

### Module Not Found

```
ModuleNotFoundError
```

**Solution**

```bash
pip install -r requirements.txt
```

---

### Virtual Environment Not Activated

Activate the virtual environment before running the project.

---

## 📜 License

This project is for learning purposes.

---

## 🙌 Author

**Nikhil Thipparthy**

- Python Developer
- React Developer
- AI & LLM Enthusiast

---

⭐ If you found this project helpful, please consider giving it a star!