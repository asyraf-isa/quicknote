# Quick Reference Notes: LLMs, RAG, Agents & MCP

---

## 1. LLM Core Concepts & Hyperparameters

* **Temperature**: Controls output randomness and creativity.
  * `0.0`: Deterministic and reproducible (ideal for coding, extraction, and math).
  * `0.7–1.0+`: Creative and varied generation.
* **Top_p (Nucleus Sampling)**: Selects tokens from the smallest set whose cumulative probability exceeds $p$ (e.g., `0.9` or `0.95`).
* **Top_k**: Restricts sampling to the top $k$ most probable tokens at each step.
* **Thinking Level**: Controls the reasoning budget for Gemini reasoning models (e.g., `"low"` for quick responses, `"high"` for deep multi-step logic).
* **Statelessness**: LLMs do not store history between API calls. Conversation history must be explicitly managed and passed back in every request.

### Code Example: Configuring Generation Parameters
```python
from langchain_google_genai import ChatGoogleGenerativeAI

# Initializing LLM with explicit hyperparameters
llm = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    temperature=0.2,
    top_p=0.95,
    top_k=40,
    thinking_level="low"
)
```

---

## 2. Prompt Engineering & LCEL Basics

### 4 Pillars of an Effective Prompt
1. **Persona**: Specify the AI's identity (e.g., `"You are a senior data engineer"`).
2. **Task**: Explicit action verb (e.g., `"Extract and summarize key metrics"`).
3. **Context**: Background knowledge, constraints, or source documents.
4. **Format**: Exact output layout (e.g., JSON schema, markdown table).

### Prompting Techniques
* **Few-Shot Prompting**: Providing input-output examples directly in the prompt to enforce output patterns.
* **Chain-of-Thought (CoT)**: Instructing the model to think step-by-step (`"Let's think step by step:"`) before providing the final answer.

### Code Example: Few-Shot Prompting & Structured Output Parsing
```python
from pydantic import BaseModel, Field
from langchain_core.prompts import FewShotChatMessagePromptTemplate, ChatPromptTemplate
from langchain_core.output_parsers import JsonOutputParser

# 1. Define Pydantic Schema
class SentimentAnalysis(BaseModel):
    sentiment: str = Field(description="Positive, Negative, or Neutral")
    confidence: float = Field(description="Confidence score between 0.0 and 1.0")

parser = JsonOutputParser(pydantic_object=SentimentAnalysis)

# 2. Few-Shot Examples
examples = [
    {"input": "The video loaded instantly and quality was high.", "output": '{"sentiment": "Positive", "confidence": 0.98}'},
    {"input": "The application kept crashing during upload.", "output": '{"sentiment": "Negative", "confidence": 0.95}'}
]

example_prompt = ChatPromptTemplate.from_messages([
    ("human", "{input}"),
    ("ai", "{output}")
])

few_shot_prompt = FewShotChatMessagePromptTemplate(
    example_prompt=example_prompt,
    examples=examples
)

# 3. Assemble LCEL Chain
final_prompt = ChatPromptTemplate.from_messages([
    ("system", "Analyze user feedback sentiment.\n{format_instructions}"),
    few_shot_prompt,
    ("human", "{text}")
]).partial(format_instructions=parser.get_format_instructions())

chain = final_prompt | llm | parser
result = chain.invoke({"text": "Audio sync was slightly delayed but tolerable."})
```

---

## 3. Multimodal Analytics & URL Context

### Image & Video Processing
Visual inputs are sent by encoding media files (images or video clips) into Base64 strings or passing binary data directly alongside prompt text.

### Code Example: Analyzing Video Clips with LangChain
```python
import base64
from langchain_core.messages import HumanMessage

# Function to encode video file to Base64
def encode_file(file_path):
    with open(file_path, "rb") as f:
        return base64.b64encode(f.read()).decode("utf-8")

video_b64 = encode_file("sample_video.mp4")

# Constructing multimodal prompt payload
message = HumanMessage(
    content=[
        {"type": "text", "text": "Describe all key events in this video clip in chronological order."},
        {
            "type": "media",
            "mime_type": "video/mp4",
            "data": video_b64
        }
    ]
)

response = llm.invoke([message])
print(response.content)
```

### URL Context Tool (Web Summarization)
Allows Gemini models to fetch and summarize online webpages directly.
* **Limits**: Max 20 URLs per request, max 34 MB per page.

```python
# Binding the URL context tool
llm_with_url = llm.bind_tools([{"url_context": {}}])
response = llm_with_url.invoke("Summarize the contents of https://example.com/article")
```

---

## 4. Retrieval-Augmented Generation (RAG)

### Workflow
1. **Index**: Split documents into chunks and store their embeddings in a vector database.
2. **Retrieve**: Find top relevant chunks matching the user's vector query.
3. **Generate**: Synthesize an answer grounded strictly in the retrieved context.

### RAG Types
* **Traditional RAG**: Vector search + prompt context insertion.
* **Advanced RAG**: Hybrid search (keyword + vector), re-ranking, and query expansion.
* **Agentic RAG**: Agent dynamically selects when and how many times to query vector stores or external APIs.

### Code Example: End-to-End Vector Search & RAG Chain
```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import MongoDBAtlasVectorSearch
from langchain_core.embeddings import Embeddings
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

# 1. Embedding Wrapper with Task Prefixes
class PrefixedEmbeddings(Embeddings):
    def __init__(self, base_embeddings):
        self._base = base_embeddings

    def embed_documents(self, texts):
        return self._base.embed_documents([f"title: none | text: {t}" for t in texts])

    def embed_query(self, text):
        return self._base.embed_query(f"task: search result | query: {text}")

# 2. Text Splitting & Vector Indexing
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
docs = text_splitter.create_documents([raw_text_data])

vector_store = MongoDBAtlasVectorSearch.from_documents(
    documents=docs,
    embedding=PrefixedEmbeddings(base_embedding_model),
    collection=mongodb_collection,
    index_name="vector_index"
)
retriever = vector_store.as_retriever(search_kwargs={"k": 3})

# 3. RAG LCEL Execution Chain
def format_docs(retrieved_docs):
    return "\n\n".join(doc.page_content for doc in retrieved_docs)

rag_prompt = ChatPromptTemplate.from_template(
    "Answer the question based strictly on the following context:\n\n{context}\n\nQuestion: {question}"
)

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("What are the system requirements for video processing?")
```

---

## 5. AI Agents, Tools & Middleware

### Agent Architecture
* **Formula**: $\text{Agent} = \text{Model} + \text{Tools} + \text{Harness}$
* **ReAct Loop**: `Thought` $\rightarrow$ `Action` $\rightarrow$ `Action Input` $\rightarrow$ `Observation` $\rightarrow$ Repeat until `Final Answer`.

### Code Example: Defining Tools, Persistence & Middleware
```python
from langchain.tools import tool
from langchain.agents import create_agent
from langgraph.checkpoint.postgres import PostgresSaver

# 1. Define Tool
@tool("video_analytics_tool", description="Extracts frame rate and resolution metadata from video IDs.")
def get_video_metadata(video_id: str) -> str:
    # Tool logic here
    return f"Video {video_id}: 1080p resolution at 60 FPS."

# 2. Configure Memory Checkpointer & Agent
checkpointer = PostgresSaver.from_conn_string("postgresql://user:pass@localhost:5432/agent_db")

agent = create_agent(
    model=llm,
    tools=[get_video_metadata],
    checkpointer=checkpointer,
    system_prompt="You are an autonomous video processing AI agent."
)

# 3. Invoke Agent with Thread Context
config = {"configurable": {"thread_id": "user_session_101"}}
result = agent.invoke({"messages": [("human", "Get metadata for video_99.")]}, config=config)
```

---

## 6. Model Context Protocol (MCP)

### What is MCP?
An open standard that connects AI applications to local/remote databases, file systems, and tools using a unified protocol (analogous to **USB-C for AI**).

### Transport Protocols
* **`stdio`**: Local process communication (standard input/output). Managed as a subprocess by the client.
* **`streamable_http`**: Remote or networked services running over HTTP.

### Code Example: Building an MCP Server & Multi-Server Client

#### 1. FastMCP Server (`dice_server.py`)
```python
import random
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Dice Service")

@mcp.tool()
def roll_dice(n_dice: int) -> list[int]:
    """Roll n six-sided dice and return the individual results."""
    return [random.randint(1, 6) for _ in range(n_dice)]

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

#### 2. Multi-Server Client Integration (`client_app.py`)
```python
import asyncio
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import create_agent

SERVERS = {
    "local_random": {
        "command": "python",
        "args": ["server_stdio.py"],
        "transport": "stdio"
    },
    "remote_dice": {
        "url": "http://localhost:8000/mcp",
        "transport": "streamable_http"
    }
}

async def run_agent():
    async with MultiServerMCPClient(SERVERS) as client:
        mcp_tools = await client.get_tools()
        agent = create_agent(model=llm, tools=mcp_tools)
        
        response = await agent.ainvoke({"messages": [("human", "Roll 3 dice for me.")]})
        print(response["messages"][-1].content)

asyncio.run(run_agent())
```
