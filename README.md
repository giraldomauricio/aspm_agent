# Vulnerabilities Correlation Agent

Version 1.0.1.e55d4d8

Application Security Posture Management Agent that leverages skills from various security vendors, along with a normalization layer that integrates infrastructure vulnerability data and application security testing data.

## What it does
This agent acts as an automated security analyst. It ingests vulnerability data from Tenable (infrastructure) and Checkmarx (application), normalizes the findings into a common JSON schema, and uses an LLM to identify compounded risks—such as an application SQL injection living on a server with an unpatched OS vulnerability. 

## How it works
The agent is built in Python using [Framework Name, e.g., LangChain]. It utilizes three custom tools:
1. A Tenable JSON parser
2. A Checkmarx JSON parser
3. A normalization engine 

Users run the agent via the CLI, provide paths to their JSON exports, and the agent outputs a summarized mitigation plan.

## Requirements

1. Python
2. Gemini or Ollama

## Setup

```bash
# Create a new environment (Optional)
virtualenv ENV
# Activate the environment
source ENV/bin/activate
# Install the requirements
pip install -r requirements.txt
# Start the agent
streamlit run app.py
```


<!-- TODO Start -->

### Code TODOs

<!-- TODO End -->
