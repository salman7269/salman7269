# Hi, I'm Salman Shaikh

### Senior AI Engineer · Generative AI · Agentic Systems · RAG · MCP

I design and ship production AI systems: multi-agent workflows, retrieval-augmented generation (RAG) pipelines and LLM assistants that work inside real business tools. Over 5 years across healthcare, life sciences and enterprise IT automation, I have owned the full lifecycle, from data pipelines and model development to fine-tuning, deployment and monitoring on AWS and Azure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-salman--shaikh--ai-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/salman-shaikh-ai/)
[![Email](https://img.shields.io/badge/Email-salmanshaikh43622%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:salmanshaikh43622@gmail.com)

---

## Featured projects

Runnable rebuilds of architectures I delivered in production, written independently with no client code or data. All of them run locally with no API keys.

**[ServiceNow AI Assistant on Azure AI Foundry with MCP](https://github.com/salman7269/foundry-servicenow-mcp-assistant)**

An IT service desk assistant that answers how-to questions from the knowledge base, raises incidents and service requests, and checks ticket status in ServiceNow. Azure AI Foundry models drive a FastAPI backend, every ServiceNow action goes through an MCP server, and nothing changes without the user's approval.

`Azure AI Foundry` `MCP` `ServiceNow` `FastAPI` `Agentic AI` `Python`

**[Verified literature research crew](https://github.com/salman7269/verified-research-crew)**

A four-agent CrewAI pipeline that researches a question against the published literature and refuses to report a claim it cannot trace back to the abstract it cites. Agents search, read, extract and write; a deterministic verification step sits between them and the report, catching invented figures, invented terms, reversed findings and fabricated sources. Anything that fails is flagged for a reviewer rather than quietly dropped.

`CrewAI` `Multi-agent` `RAG` `PubMed` `Hallucination detection` `Python`

**[Biomedical RAG assistant with a measured retrieval harness](https://github.com/salman7269/biomed-rag-assistant)**

An evidence-grounded question answering system over biomedical abstracts, built so the retrieval is measured rather than asserted. BM25, LSA dense retrieval and reciprocal rank fusion run against a labelled 26-question set, and an ablation turns off one index decision at a time to show what each is actually worth. Answers carry citations, and groundedness is scored against the passages retrieved.

`RAG` `BM25` `Hybrid retrieval` `Evaluation` `nDCG` `Python`

**[Drug-target discovery: direction prediction and target ranking](https://github.com/salman7269/drug-target-discovery)**

A protein-protein interaction direction model and an XGBoost target ranker, built around an evaluation harness that measures what the split is worth. Holding out proteins instead of edges drops AUC by 0.078; holding out whole indications and dropping publication counts drops nDCG@10 by 0.195. A feature-gain breakdown shows 83% of the ranker's signal coming from how well studied a target already is.

`TensorFlow` `XGBoost` `Learning to rank` `Leakage-aware evaluation` `Python`

---

## What I build

- **Agentic AI and multi-agent systems.** CrewAI, LangGraph and LangChain agents that search, extract, validate, summarise and write structured reports, with tool and function calling.
- **RAG chatbots and knowledge assistants.** Answers grounded in your documents and databases, using vector search (FAISS, ChromaDB) and evaluation (RAGAS) to keep responses faithful to the source.
- **Enterprise AI assistants with MCP.** Model Context Protocol integrations that let an assistant act in tools such as ServiceNow: create incidents, raise service requests, look up knowledge-base articles.
- **Conversational analytics and text-to-SQL.** Plain-English questions turned into verified database queries, charts and dashboards.
- **Model-agnostic LLM orchestration.** One application that can switch between OpenAI GPT, Claude, DeepSeek and LLaMA without a rewrite.
- **Fine-tuning and custom machine learning.** LoRA / PEFT fine-tuning, transfer learning, ranking and prediction models, neural networks.
- **MLOps and deployment.** Docker, Kubernetes, MLflow and CI/CD, with model monitoring and drift detection on AWS SageMaker and Azure AI Foundry.

---

## Selected work

> Client and employer names are withheld, and the source code for this work is private under confidentiality agreements. Details are kept at a level that is safe to share.

**Multi-tenant conversational analytics platform (SaaS)**
- Agentic query service that turns plain-English questions into verified, tenant-scoped SQL, MongoDB or spreadsheet queries, using staged agents with layered verification and targeted self-repair.
- Document assistant with hybrid RAG, conversation memory, multilingual answers and voice input.
- Chat over company data and dashboards generated from plain-English questions, with embedded charts and summaries.
- *Stack:* Python, FastAPI, NestJS, Next.js, MongoDB, Redis

**Enterprise IT support assistant (MCP + Azure AI Foundry)**
- Natural-language assistant that creates incidents, raises service requests and retrieves knowledge-base articles in ServiceNow through the Model Context Protocol.
- Modular MCP architecture: new enterprise systems connect through standard contracts instead of custom point-to-point connectors.
- Model-agnostic orchestration across OpenAI GPT, Claude and DeepSeek, with intelligent tool selection.
- **Result:** L1 IT support workflows automated end to end, with far less manual intervention and integration overhead.
- *Stack:* Azure AI Foundry, Azure OpenAI, MCP, ServiceNow, Python, REST APIs

**Multi-agent research and insight extraction (CrewAI)**
- Specialised agents for web search, data extraction, validation, summarisation and structured report generation from scientific publications and online healthcare sources.
- **Result:** manual research and information-retrieval time cut by more than 60%, with research-ready datasets as output.
- *Stack:* CrewAI, LangChain, LLMs, Serper API, Zyte API, Python
- *Independent rebuild of this design:* [verified-research-crew](https://github.com/salman7269/verified-research-crew)

**Biomedical RAG chatbot for researchers**
- Real-time assistant grounded in PubMed and proprietary life-science databases, giving evidence-backed answers to bioinformatics teams.
- Low-latency retrieval and inference pipelines built for live research workflows, with retrieval quality measured using RAGAS.
- *Stack:* RAG, FAISS, ChromaDB, embeddings, RAGAS, FastAPI, React, Python
- *Independent rebuild of this design:* [biomed-rag-assistant](https://github.com/salman7269/biomed-rag-assistant)

**Machine learning for drug discovery**
- Neural network that predicts directionality in protein-protein interaction networks, supporting pathway reconstruction and drug-target identification.
- XGBoost ranking model that prioritises therapeutic targets by indication using druggability, novelty and literature features.
- *Stack:* TensorFlow, XGBoost, scikit-learn, Pandas, NumPy, SQL
- *Independent rebuild of this design:* [drug-target-discovery](https://github.com/salman7269/drug-target-discovery)

---

## Tech stack

**Generative AI and LLMs**

![OpenAI](https://img.shields.io/badge/OpenAI_GPT-412991?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat-square)
![LLaMA](https://img.shields.io/badge/LLaMA-0467DF?style=flat-square&logo=meta&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LoRA / PEFT](https://img.shields.io/badge/LoRA_%2F_PEFT-555555?style=flat-square)

**Agents and orchestration**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat-square)

**RAG, vector search and evaluation**

![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square)
![RAGAS](https://img.shields.io/badge/RAGAS-6A5ACD?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)
![LangFuse](https://img.shields.io/badge/LangFuse-0A0A0A?style=flat-square)

**Machine learning and deep learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Cloud, MLOps and backend**

![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=flat-square)
![AWS SageMaker](https://img.shields.io/badge/AWS_SageMaker-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## How I work

- **Clear scope first.** Requirements, milestones and success criteria agreed in writing before any code.
- **Measured quality.** Evaluation built in (RAGAS, LangSmith, LangFuse), so you see how accurate the system is, not just a demo.
- **Production-minded.** Logging, monitoring, versioned prompts and models, and documentation your team can maintain.
- **Confidential by default.** Client names, data and code are never shared, as this profile shows.
- **Remote from India (IST).** Meetings with UK, EU and US time zones by arrangement.

---

## Domains

Healthcare and life sciences · Bioinformatics · Pharma R&D and drug discovery · Epidemiology research · Enterprise IT service management (ITSM) automation

## Education and certifications

- B.Sc. Mathematics: linear algebra, statistics, probability, calculus
- Claude Code 101 and Claude 101 (Anthropic)
- Microsoft 365 Copilot and AI Fluency (Microsoft)
- Machine Learning and Python Programming (Great Learning)

---

## Repository index

**AI engineering reference builds** — runnable, tested, CI green

- [foundry-servicenow-mcp-assistant](https://github.com/salman7269/foundry-servicenow-mcp-assistant) — Azure AI Foundry models, MCP tool layer, ServiceNow actions behind a FastAPI backend
- [verified-research-crew](https://github.com/salman7269/verified-research-crew) — four-agent CrewAI pipeline that refuses to report a claim it cannot trace to its source
- [biomed-rag-assistant](https://github.com/salman7269/biomed-rag-assistant) — hybrid retrieval with a labelled question set and an ablation over index decisions
- [drug-target-discovery](https://github.com/salman7269/drug-target-discovery) — PPI direction model and XGBoost target ranker, measured under leakage-free splits

**Applied generative AI**

- [chatbot_using_gemini_LLM](https://github.com/salman7269/chatbot_using_gemini_LLM) — Streamlit chatbot built on Google Gemini
- [Image-Analysis-using-Gemini-Pro-Vision](https://github.com/salman7269/Image-Analysis-using-Gemini-Pro-Vision) — multimodal image analysis with Gemini Pro Vision

**Machine learning foundations**

- [Insurance_Amount_prediction](https://github.com/salman7269/Insurance_Amount_prediction) — regression model served through Flask
- [ASD_child](https://github.com/salman7269/ASD_child) — screening classifier with a Flask front end
- [Linear_Regression](https://github.com/salman7269/Linear_Regression) — regression fundamentals, worked through in a notebook

**Earlier QA automation work**

- [Selenium_maven](https://github.com/salman7269/Selenium_maven) — Selenium WebDriver suite in Java with Maven
- [orangeHRM](https://github.com/salman7269/orangeHRM) — web test automation against the OrangeHRM application

Client platform work — a multi-tenant AI analytics product spanning ten private repositories across tenant frontends, platform services and Python AI backends — is under NDA and not public. Happy to walk through the architecture and my contribution on a call.

---

**Have a workflow to automate or an AI product idea to discuss?** Message me on [LinkedIn](https://www.linkedin.com/in/salman-shaikh-ai/) or by [email](mailto:salmanshaikh43622@gmail.com).
