# Day 2a – Agent Tools (Kaggle 5 Days of AI)

This repository is based on the Kaggle notebook [“Day 2a – Agent Tools”](https://www.kaggle.com/code/kaggle5daysofai/day-2a-agent-tools) from the Kaggle 5 Days of AI challenge.  
It covers the concept of using tools with AI agents — how to build, integrate and use them.

---

## 🧠 What you’ll learn  
- How agents can call external tools or APIs.  
- How to wrap custom functions as tools for an agent.  
- Using the `agent.tools` pattern (or equivalent) to extend agent capabilities.

---

## 🛠 Code Example

```python
from agent_agent import ToolAgent
from tools import CurrencyConverterTool

currency_tool = CurrencyConverterTool(api_key=YOUR_KEY)
agent = ToolAgent(tools=[currency_tool])

agent.run("Convert 100 USD to INR")

kaggle5daysai-day2a-agent-tools/
│
├── tools/
│   ├── __init__.py
│   └── currency_converter.py
│
├── agent/
│   ├── __init__.py
│   └── tool_agent.py
│
├── notebooks/
│   └── Day2a-AgentTools.ipynb
│
└── README.md


python 3.10+
openai
python-dotenv
requests

# Openai-adk-agent-tools
