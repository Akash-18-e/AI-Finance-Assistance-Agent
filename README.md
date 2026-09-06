AI Finance Assistance Agent

An AI-powered finance assistance agent designed to understand finance-related queries and provide intelligent, context-aware responses using LLMs, tool calling, web search, and financial APIs.

📌 Overview

The AI Finance Assistance Agent is an agent-based application that allows users to interact with an AI assistant using natural language for finance-related tasks.

Instead of relying only on static LLM knowledge, the agent can use external tools to retrieve relevant information and perform operations when required.

Example Queries
What is the current price of Apple stock?

What is the FD interest rate for a particular bank?

Calculate the return if I invest ₹50,000 at 7% for 3 years.

What are the latest financial updates?

Explain compound interest with an example.

✨ Key Features
🤖 AI-powered finance assistant
💬 Natural-language financial queries
🔎 Web search for current information
🛠️ Tool calling for task-specific operations
🧮 Financial calculations
📊 Access to external financial information through APIs/tools
🧠 LLM-based query understanding and response generation
🔄 Agent-based workflow for selecting appropriate tools

🏗️ System Architecture
                    ┌─────────────────────┐
                    │       User          │
                    │ Finance Query       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Finance Agent     │
                    │   Google ADK        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │        LLM          │
                    │ Query Understanding │
                    │ & Decision Making   │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
             ┌─────────────┐       ┌─────────────┐
             │   Tools /   │       │ Web Search  │
             │    APIs     │       │             │
             └──────┬──────┘       └──────┬──────┘
                    │                     │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │     Tool Results    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │        LLM          │
                    │ Response Generation │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Final Response    │
                    └─────────────────────┘
                    
🛠️ Technologies Used
Technology	Purpose
Python	Core application development
Google ADK	Agent development and orchestration
LLM	Natural-language understanding and response generation
Groq	LLM inference
Qwen	Language model
LiteLLM	LLM integration/interface
APIs	Retrieval of external financial information
Web Search	Access to current financial information
Tool Calling	Allows the agent to select and execute appropriate tools

⚙️ How It Works
1. User Query

The user provides a finance-related query in natural language.

"Calculate the compound interest on ₹50,000 at 7% for 3 years."
2. Agent Receives the Query

The Finance Assistance Agent receives and analyzes the request.

3. Query Understanding

The LLM determines what the user is asking and whether external information or a specific tool is required.

4. Tool Selection

If necessary, the agent invokes an appropriate tool.

For example:

Financial calculation → Calculation tool

Current information → Web search / API

General explanation → LLM
5. Tool Execution

The selected tool/API processes the request and returns the required information.

6. Response Generation

The LLM uses the available results to generate a clear response for the user.

7. Final Answer

The user receives the final finance-related response.

