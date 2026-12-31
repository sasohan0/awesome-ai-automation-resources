# ⚡ Awesome AI Automation & Agentic Engineering

![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305938d6b969f0cd19aa2e9442b3pe58ceedad/media/badge.svg) ![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-ff6e5c) ![Python](https://img.shields.io/badge/Python-Agentic_AI-blue)

A curated list of **production-grade** tools, frameworks, and libraries for building Autonomous AI Agents, RAG Systems, and Business Automations.

**Focus:** Moving beyond "demos" to real-world reliability using **n8n**, **Python**, and **LLMs**.

---

## 📖 Contents
- [Orchestration (Low-Code)](#-orchestration-low-code)
- [Agent Frameworks (Pro-Code)](#-agent-frameworks-pro-code)
- [The "Brains" (LLM Inference)](#-the-brains-llm-inference)
- [The "Eyes" (Web Scraping for AI)](#-the-eyes-web-scraping-for-ai)
- [The "Memory" (Vector DBs & RAG)](#-the-memory-vector-dbs--rag)
- [Local AI & Privacy](#-local-ai--privacy)
- [Learning Resources](#-learning-resources)

---

## 🔗 Orchestration (Low-Code)
*The control center for connecting APIs and AI agents.*

* **[n8n](https://n8n.io/)** - The absolute best for workflow automation. Fair-code, self-hostable, and handles complex logic better than Zapier.
* **[Flowise](https://flowiseai.com/)** - specific drag-and-drop tool for building LLM apps (Chatbots, RAG). Great for quick prototyping.
* **[LangFlow](https://github.com/logspace-ai/langflow)** - A UI for LangChain, allowing you to visualize complex Python agent logic.
* **[NeoMundi community node for n8n](https://github.com/neomundi-io/n8n-nodes-neomundi)** - Checks model token usage locally inside n8n workflows and can optionally submit a measurement.

## 🐍 Agent Frameworks (Pro-Code)
*Python libraries for building custom, high-complexity agents.*

* **[CrewAI](https://www.crewai.com/)** - Framework for orchestrating role-playing autonomous agents. Great for "Team" based architectures.
* **[LangChain](https://www.langchain.com/)** - The industry standard for chaining LLM calls. Complex but powerful.
* **[PydanticAI](https://github.com/pydantic/pydantic-ai)** - A newer, cleaner way to build agents using standard Python data validation.
* **[AutoGen](https://microsoft.github.io/autogen/)** - Microsoft's framework for multi-agent conversation and collaboration.

## 🧠 The "Brains" (LLM Inference)
*Where to get the intelligence.*

* **[Groq](https://groq.com/)** - The fastest inference engine on the market. Essential for real-time voice or chat agents (Llama 3 speeds are insane).
* **[OpenRouter](https://openrouter.ai/)** - A unified API to access ALL models (Claude, GPT-4, Llama) with one key. Best for testing.
* **[Anthropic (Claude 3.5 Sonnet)](https://www.anthropic.com/)** - Currently the best model for *coding* and complex reasoning tasks.

## 👀 The "Eyes" (Web Scraping for AI)
*Tools specifically designed to turn websites into Clean Markdown for LLMs.*

* **[Firecrawl](https://www.firecrawl.dev/)** - Converts any website into clean Markdown/JSON. Perfect for RAG data ingestion.
* **[Crawl4AI](https://github.com/unclecode/crawl4ai)** - An open-source, async web crawler for LLMs. Fast and free.
* **[ScrapeGraphAI](https://github.com/VinciGit00/Scrapegraph-ai)** - Python library that uses LLMs to scrape websites based on natural language instructions.

## 💾 The "Memory" (Vector DBs & RAG)
*Storing knowledge for your agents.*

* **[Pinecone](https://www.pinecone.io/)** - The standard managed vector database. Serverless option is great for starters.
* **[ChromaDB](https://www.trychroma.com/)** - Open-source, embedding database. Best for running **locally** on your machine.
* **[Supabase (pgvector)](https://supabase.com/)** - If you already use Postgres, this is the best way to add vector search.

## 🔒 Local AI & Privacy
*Running models on your own hardware (Zero Cost).*

* **[Ollama](https://ollama.com/)** - The easiest way to run Llama 3, Mistral, and Gemma locally on Mac/Linux/Windows.
* **[LM Studio](https://lmstudio.ai/)** - A nice UI for downloading and running quantized models (GGUF format).

---

## 📚 Learning Resources

### 👤 The "Authentic" Engineer (My Guides)
* **[n8n Authentic Workflows](https://github.com/sasohan0/n8n-authentic-workflows)** - My repository of production-ready, downloadable agent workflows.
* **[Daily AI Newsletter](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7399354044802199552)** - I share daily breakdowns of how to build these tools on LinkedIn.

### 🌐 Communities
* **[r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/)** - Best place for open-source AI news.
* **[n8n Community Forum](https://community.n8n.io/)** - Essential for debugging workflows.

---

## 🤝 Contribution
Found a tool that saves you time?
1. Fork this repo.
2. Add the tool to the relevant category.
3. Submit a PR!

**Maintained by [Solih Ahmad Sohan](https://github.com/sasohan0)**
