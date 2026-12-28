# AI Agents (15 notebooks)

Module 4 of the Generative AI track. From a rule-based agent loop to a complete multi-agent
application with LangChain and LangGraph — planning, tools, memory, ReAct, evaluation and
safety, all runnable offline.

## What you will learn

- The agent loop: state, sensors, actuators, drift and hysteresis (01)
- The LLM-based architecture: instructions, tools, memory, planning, execution (02)
- Reasoning and planning: decomposition, ordering, replanning (03)
- Tool and function calling: validation funnels, safe dispatch (04)
- Memory: transcript, stores, compaction, persistence (05)
- ReAct: interleaving thought, action, observation (06)
- Single-agent systems: the production workhorse (07)
- LangChain: the real library, driven offline (08)
- LangGraph: nodes, edges, state, loops (09)
- Stateful graph workflows: conditional routing, checkpoints, resume (10)
- Multi-agent systems: roles, topologies, parallelism (11)
- Communication protocols: routing, shared state, joins (12)
- Evaluation and observability: metrics and traces (13)
- Safety and guardrails: layered defences, approval gates (14)
- A complete multi-agent support-desk application (15)

## Prerequisites

The Prompt Engineering, RAG and Fine-Tuning modules (recommended order), Python.

## Run

```bash
pip install "numpy>=2.0" "pandas>=2.2" "matplotlib>=3.9"
# notebooks 08-10 additionally:
pip install "langchain>=1.7" "langgraph>=1.3"
jupyter notebook
```

Tested with langchain 1.7.1, langchain-core 1.9.7, langgraph 1.3.6 on Python 3.12
(CPU-only). All fifteen notebooks were executed top-to-bottom and saved with their real
outputs; the model "calls" are deterministic offline mocks, so every run reproduces.

Notebooks 08-10 use the real LangChain/LangGraph APIs. Some classic APIs referenced in
passing (AgentExecutor, ConversationBufferMemory) were removed in LangChain 1.0; the
notebooks point at their modern equivalents where they come up.

## Notebook index

1. 01_Introduction_to_AI_Agents
2. 02_LLM_Based_Agent_Architecture
3. 03_Agent_Reasoning_and_Planning
4. 04_Tool_Calling_and_Function_Calling
5. 05_Agent_Memory_and_Context_Management
6. 06_ReAct_Architecture
7. 07_Single_Agent_Systems
8. 08_LangChain_Agent_Framework
9. 09_LangGraph_Fundamentals
10. 10_Agent_State_and_Graph_Based_Workflows
11. 11_Multi_Agent_Systems
12. 12_Agent_Communication_and_Collaboration
13. 13_Agent_Evaluation_and_Observability
14. 14_Agent_Safety_and_Guardrails
15. 15_Complete_Multi_Agent_Application

Follow the order: notebook 15 assembles patterns from every previous notebook.
