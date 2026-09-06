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

  Steps to Run Locally

Prerequisites

Make sure the following are installed on your Mac:

Python 3

Git

Google ADK

1. Clone the Repository

Open Terminal and run:

git clone https://github.com/YOUR_USERNAME/AI-Finance-Assistance-Agent.git
cd AI-Finance-Assistance-Agent

2. Create a Virtual Environment

python3 -m venv venv

Activate the virtual environment:

source venv/bin/activate

3. Install Dependencies

pip install -r requirements.txt

4. Configure Environment Variables

Copy the example environment file:

cp .env.example .env

Open the .env file and add your actual API key:

GROQ_API_KEY=your_groq_api_key_here

Do not upload or commit the .env file to GitHub.

5. Run the Agent

Start the Google ADK web interface:

adk web

Open the local URL displayed in the terminal in your browser.

6. Deactivate the Virtual Environment

When you are finished, you can deactivate the virtual environment:

deactivate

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
