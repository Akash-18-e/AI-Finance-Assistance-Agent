# AI Finance Assistance Agent

## Overview

An AI-powered finance assistance agent that understands finance-related queries and provides intelligent responses using LLMs, tool calling, web search, and financial APIs.

## Core Functionalities

- AI-powered finance assistance
- Natural-language query understanding
- Web search for current financial information
- Tool calling for task-specific operations
- Financial calculations
- Retrieval of financial information through APIs
- Context-aware response generation

## Technologies Used

- **Python** – Core development
- **Google ADK** – Agent development and orchestration
- **Groq** – LLM inference
- **Qwen** – Language model
- **LiteLLM** – LLM integration
- **Web Search** – Current information retrieval
- **Financial APIs** – External financial data
- **Tool Calling** – Task-specific tool execution

## Sample Query

**User:**
> What is the current FD interest rate for a particular bank?

**Other examples:**

- What is the current price of Apple stock?
- Calculate the return if I invest ₹50,000 at 7% for 3 years.
- What are the latest financial updates?
- Explain compound interest with an example.

## Workflow

```text
User Query
    ↓
Finance Assistance Agent
    ↓
LLM Query Understanding
    ↓
Tool / Web Search / API
    ↓
Process Retrieved Information
    ↓
LLM Response Generation
    ↓
Final Answer
