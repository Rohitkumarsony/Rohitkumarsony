<h1 align="center">Hi, I'm Rohit 👋</h1>

<p align="center">
  AI/ML Engineer in Mohali, India. I build LLM systems that have to survive real users.
</p>

<p align="center">
  <a href="https://rohitai.in"><img src="https://img.shields.io/badge/Portfolio-rohitai.in-111827?style=flat-square" /></a>
  <a href="https://www.linkedin.com/in/rohit-kumar-0993ab232"><img src="https://img.shields.io/badge/LinkedIn-Rohit%20Kumar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://huggingface.co/rohitkumarai"><img src="https://img.shields.io/badge/Hugging%20Face-rohitkumarai-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /></a>
  <a href="mailto:rohitkrsoni1999@gmail.com"><img src="https://img.shields.io/badge/Email-rohitkrsoni1999%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
</p>

---

### A bit about me

I've spent about 3 years turning AI ideas into things people actually use: RAG search, agents that call real tools, voice assistants you can talk to over the phone, and the data pipelines behind them.

The part I enjoy most is what happens after the demo works. That's when you find out what breaks when two requests arrive at the same moment, why the response took 6 seconds, or how to make sure an LLM writing SQL can't drop a table. Most of my work is fixing those problems.

Right now I'm an **Assistant Manager, Tech Development (AI/ML)** at **ECOS (India) Mobility & Hospitality**, leading work on a multilingual AI assistant for ride booking and trip management, over chat and real-time voice.

> Most of my production code lives in private company repos. What you see here are side projects, experiments and things I've built to learn.

---

### What I'm working on

- 🚗 **Agentic ride assistant at ECOS.** Text and speech-to-speech in any language (English, Hindi, Arabic, Spanish so far), built on LangGraph and MCP tools
- ⚡ **Making it fast.** We cut average response time by about 70% by measuring model, tool, database and context-loading time separately, then moving blocking work off the response path
- 🗄️ **Text-to-SQL for business users** with three layers of safety: query validation, execution limits and a read-only database user
- 📊 **PySpark and Kafka pipelines** for high-volume transaction data, feeding demand forecasting and anomaly detection models

---

### Experience

| Role | Company | When |
|:--|:--|:--|
| Assistant Manager, Tech Development (AI/ML) | ECOS (India) Mobility & Hospitality Ltd. | Sep 2026 – now |
| AI/ML Engineer | Suffescom Solutions | Mar 2026 – Jun 2026 |
| Associate AI/ML Engineer | Eminence Internet Technology | Apr 2024 – Mar 2026 |
| Software Developer | Code Insects | Jan 2024 – Mar 2024 |
| Software Developer | Shine Dezign | Jun 2023 – Sep 2023 |

<details>
<summary><b>What I did at each place</b></summary>
<br/>

**ECOS (India) Mobility & Hospitality**
- Leading the multilingual agentic assistant covering 3 workflows: ride booking, tracking and trip management
- ~70% lower average response time after profiling each stage of the pipeline
- Natural-language-to-SQL with validation, execution controls and read-only access
- 4-stage PySpark + Kafka pipelines (ingest, clean, validate, aggregate) plus forecasting and anomaly models

**Suffescom Solutions**
- AI backends for clients as Dockerized FastAPI services on AWS EC2, with CI/CD gates that only ship a model if it matches or beats the current one
- RAG chatbots over company documents (Pinecone, ChromaDB) with metadata filters and cited sources
- Multi-agent workflows in LangGraph and CrewAI with fixed agent roles, tool boundaries and retries, reaching client systems only through scoped MCP tools
- SFT and LoRA/QLoRA fine-tuning of open-source LLMs, about 12% better accuracy on a held-out test set

**Eminence Internet Technology**
- RAG knowledge search on LangChain, LlamaIndex, Pinecone and ChromaDB, serving 100K+ queries a day
- Agentic workflows taken from prototype to production: intent routing, tool calling, memory, multi-step execution
- Real-time voice assistants over WebSockets and WebRTC, with Deepgram, ElevenLabs and Twilio and automatic fallback between them
- Fine-tuned BERT, T5 and LLaMA, each benchmarked against a baseline before release
- Async FastAPI services on PostgreSQL and Redis with concurrency control, idempotent requests and timeouts
- n8n, Zapier and Zoho automations that saved the team about 10 hours a week

</details>

---

### Projects I'm proud of

**🚕 Agentic Ride Booking & Trip Assistant (text + voice)**
`LangGraph` `Gemini` `MCP` `FastAPI` `WebSockets` `Redis` `MongoDB` `MySQL` `ElevenLabs`

One pipeline serves both chat and speech-to-speech: intent check, context summary, role-based authorization, parameterized retrieval, then filtering of sensitive fields, all over read-only MCP tools. The hardest part was concurrency. Two messages from the same user arriving together could create a double booking, so it uses per-user ordered processing, expiring Redis locks, idempotency keys, consistent lock ordering and safe retries. Summaries and chat history are written in background threads so they never slow down the reply.

**🏥 Healthcare Voice Appointment Agent**
`LangGraph` `Twilio` `Deepgram` `ElevenLabs` `FAISS` `RapidFuzz` `PostgreSQL` `Redis`

A phone agent that books, reschedules and cancels appointments. It maps symptoms to the right specialty using BGE embeddings in FAISS and escalates urgent calls. Speech-to-text often gets names wrong, so it fuzzy-matches with RapidFuzz and only updates a record above a confidence threshold, after reading it back to the caller. Double booking is blocked by Redis slot holds plus a unique doctor-slot constraint in Postgres.

**🎧 Deepfake Audio Detection**
`Wav2Vec2` `PyTorch` `scikit-learn` `FastAPI`

Tells real voices from AI-generated ones using Wav2Vec2 embeddings and a set of classifiers benchmarked against each other. Reached 97.7% accuracy and is served through a FastAPI endpoint.

**📉 Sales Decline Root-Cause Analysis & Forecasting**
`Pandas` `statsmodels` `LightGBM` `SHAP` `Prophet` `Streamlit`

Splits sales into trend, seasonality and structural change, with statistical tests to separate a real decline from a normal seasonal dip. LightGBM + SHAP measure how much price, promotion, product, region and channel each contribute. Prophet forecasts reach about 9% MAPE with time-based validation that avoids leakage. Everything is in a Streamlit dashboard with drill-downs.

**🔍 Visual Quality Inspection**
`OpenCV` `PyTorch` `Albumentations` `FastAPI` `Docker`

Defect detection with transfer-learning CNNs. 0.93 precision and 0.91 recall, better than the classical computer-vision baseline it replaced. Runs as a Dockerized FastAPI service with GPU request batching.

<details>
<summary><b>More things I've built</b></summary>
<br/>

- **Real-time data pipeline & ETL platform:** Kafka + Spark with idempotent writes and data-quality checks
- **Agentic learning & evaluation engine:** a physics tutor that answers from textbook pages with citations (Pinecone, MySQL, Neo4j, MCP)
- **Business forecasting & demand prediction:** LightGBM and Prophet with SHAP explanations and anomaly detection
- **Distributed web scraping engine:** Selenium workers fed from Redis queues
- **IoT smart TV control:** an MQTT + ADB bridge for Hisense and Fire TV
- **Multi-agent workflows in n8n:** OpenAI agents routed by intent, with MongoDB memory
- **[MCP tutorial](https://mcp-tutorial-tan.vercel.app):** a hands-on walkthrough of the Model Context Protocol

</details>

---

### Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,pytorch,tensorflow,sklearn,opencv,postgres,mysql,mongodb,redis,docker,aws,linux,git,githubactions&perline=15" />
</p>

<details>
<summary><b>Full list</b></summary>
<br/>

- **LLMs & agents:** LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, MCP, tool calling, text-to-SQL, Ragas, OpenAI, Gemini, Claude, LLaMA
- **Fine-tuning:** SFT, LoRA, QLoRA, Hugging Face Transformers, BERT, T5
- **ML & data science:** PyTorch, TensorFlow, scikit-learn, XGBoost, LightGBM, Prophet, statsmodels, SHAP, Pandas, NumPy
- **Voice:** Whisper, Deepgram, ElevenLabs, Twilio, WebRTC, streaming STT/TTS
- **Data engineering:** PySpark, Apache Kafka, ETL
- **Databases & vector stores:** PostgreSQL, MySQL, MongoDB, Redis, Neo4j, Pinecone, ChromaDB, Qdrant, FAISS
- **Backend:** FastAPI, Flask, Django, AsyncIO, Celery, WebSockets
- **MLOps:** Docker, CI/CD, DVC, model versioning and monitoring, AWS (EC2, S3)
- **Automation:** n8n, Zapier, Zoho, Selenium, Playwright, Scrapy

</details>

---

### Things I care about when building

- **Measure first.** Before optimizing, I time each stage separately. The slow part is usually not the one you expect
- **LLMs get the least access possible.** Read-only users, scoped tools, validated queries
- **Retries must be safe.** Idempotency keys and locks, because users double-tap and networks retry
- **A new model has to beat the old one** on a held-out set before it ships

---

### Currently learning

Better LLM evaluation, cheaper inference (quantization and batching), and multimodal agents that work with voice and vision together.

---

<p align="center">
  B.Tech CSE, Swami Vivekanand Institute of Engineering & Technology (2020–2024)<br/><br/>
  Open to conversations about AI engineering roles, LLM systems and interesting problems.<br/>
  The easiest way to reach me is <a href="mailto:rohitkrsoni1999@gmail.com">email</a> or <a href="https://www.linkedin.com/in/rohit-kumar-0993ab232">LinkedIn</a>.
</p>
