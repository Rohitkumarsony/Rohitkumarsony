<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Rohit%20Kumar&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%2FML%20Engineer%20%C2%B7%20LLM%20Systems%20%C2%B7%20Agentic%20AI%20%C2%B7%20Voice%20AI&descAlignY=58&descSize=17&descColor=c4b5fd" />

<a href="https://rohitai.in">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=I+build+LLM+systems+that+hold+up+under+real+traffic;Agents+%C2%B7+RAG+%C2%B7+Voice+AI+%C2%B7+ML+%C2%B7+Data+pipelines;Measure+first%2C+then+optimize" />
</a>

<br/>

<a href="https://rohitai.in"><img src="https://img.shields.io/badge/Portfolio-rohitai.in-7c3aed?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/rohit-kumar-0993ab232"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://huggingface.co/rohitkumarai"><img src="https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /></a>
<a href="mailto:rohitkrsoni1999@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

---

## 👋 Hey, I'm Rohit

I'm an AI/ML engineer from Punjab, India, with about 3 years of building AI that real people use every day: agents that book and manage things, RAG search over large document sets, voice assistants you can talk to on a phone call, and the ML and data pipelines underneath.

I like the work that starts **after** the demo works. What happens when the same user sends two messages at once? Why did that reply take six seconds? How do you let an LLM query a database without trusting it with the database? Most of what I build is about answering those questions properly.

These days I lead AI/ML development on a multilingual agentic assistant that works over both chat and real-time voice.

> 🔒 Most of my production work lives in private repos. The projects below are described at a high level, with no client or internal details.

---

## 📈 A few numbers I'm proud of

<div align="center">

| | | |
|:--:|:--:|:--:|
| **100K+**<br/><sub>RAG queries served per day</sub> | **~70%**<br/><sub>faster average response time on an agentic assistant</sub> | **~12%**<br/><sub>accuracy gain from LoRA / QLoRA fine-tuning</sub> |
| **97.7%**<br/><sub>accuracy detecting deepfake audio</sub> | **100K+**<br/><sub>websites crawled by a distributed scraper</sub> | **~10 hrs**<br/><sub>of manual work saved every week with automation</sub> |

</div>

---

## 🚀 Featured projects

### 🤖 Agentic AI

---

#### 1. Multilingual Ride Booking & Trip Assistant (text + real-time voice)

![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

An assistant that lets people book, track and manage rides in their own language, by typing or just talking. Text and speech-to-speech go through the same pipeline, so both behave exactly the same.

**What made it interesting**
- 🔐 **The LLM never gets the keys.** It only outputs an intent and parameters. Data access is read-only through MCP tools, and what each role can see is decided on the server, not by the model
- 🔁 **No double bookings.** Two messages from one user can arrive at the same moment, so requests are processed in order per user, with expiring distributed locks, idempotency keys on every request and a fixed lock order
- ⚡ **Fast replies.** Rolling summaries and chat-history writes happen *after* the reply is sent, in the background. Profiling each stage separately (model, tools, database, context loading) is what brought the average response time down by about 70%
- 🌍 Handles English, Hindi, Arabic, Spanish and more without separate flows

<details>
<summary><b>See the pipeline</b></summary>

```mermaid
flowchart LR
    A["Text or streamed voice"] --> B["Intent detection"]
    B --> C["Load memory"]
    C --> D["Role-based authorization"]
    D --> E["Parameterized retrieval<br/>(read-only MCP tools)"]
    E --> F["Sensitive-field filtering"]
    F --> G["Response (text or voice)"]
    G -.->|after reply| H["Background memory update"]
```

</details>

---

#### 2. AI Physics Tutor: Learning & Evaluation Engine

![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Ragas](https://img.shields.io/badge/Ragas-FF6B35?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)

A tutor that teaches physics **from the student's own textbook** and cites the exact pages. It explains concepts, clears doubts, makes practice questions at three difficulty levels, runs NEET- and Olympiad-level tests, and helps with revision.

**What made it interesting**
- 📚 **Answers only from the book.** Each PDF is parsed page by page, stored in MySQL as the source of truth, embedded into Pinecone, and mapped as a book → chapter → topic → page graph in Neo4j
- ✅ **Every answer is checked.** After retrieval, MCP fetches the full page text, the answer is generated from those pages only, and a citation check runs before the student sees it. Unsupported claims get flagged
- 📝 **Real grading.** MCQs are graded automatically, and short answers against a rubric
- 🧪 **No release without evaluation.** Ragas (faithfulness, context precision) runs on a fixed test set before every release. Popular answers are cached in Redis, with a lock so a burst of identical questions doesn't hit the LLM all at once

<details>
<summary><b>See the question flow</b></summary>

```mermaid
flowchart LR
    A["Student question"] --> B["Intent detection"]
    B --> C["Filtered vector search<br/>(Pinecone)"]
    C --> D["MCP fetches full pages<br/>(MySQL)"]
    D --> E["Answer from those<br/>pages only"]
    E --> F["Citation check"]
    F --> G["Answer + page references"]
```

</details>

---

#### 3. Voice Appointment Booking Agent for Healthcare

![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=flat-square)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=flat-square&logoColor=black)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0081CB?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

A phone agent that picks up the call and books, reschedules or cancels appointments, like a receptionist who never puts you on hold.

**What made it interesting**
- 🩺 **Symptom to specialist.** Describe what's wrong and BGE embeddings in FAISS match it to the right specialty
- 🗣️ **Speech-to-text gets names wrong.** So names are fuzzy-matched with RapidFuzz, and a record only changes above a confidence threshold *and* after reading it back to the caller. Otherwise the agent asks a clarifying question
- 📅 **Two callers, one slot.** Redis holds the slot during the call, and a unique (doctor, slot) constraint in PostgreSQL makes double booking impossible
- 🚨 Urgent phrases get the call transferred to staff, freed slots go to a waitlist, reminders arrive by SMS with reply-to-confirm, and patient details are masked in logs

<details>
<summary><b>See the call flow</b></summary>

```mermaid
flowchart LR
    A["Incoming call"] --> B["Streaming speech-to-text"]
    B --> C["Intent + patient verification"]
    C --> D["Symptom → specialty search"]
    D --> E["Fuzzy doctor / record match"]
    E --> F["Hold slot + read back"]
    F --> G["Save + SMS confirmation"]
```

</details>

---

### 🧠 Machine Learning & Deep Learning

---

#### 4. Deepfake Audio Detection

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Wav2Vec2](https://img.shields.io/badge/Wav2Vec2-FFD21E?style=flat-square&logoColor=black)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

Voice cloning is getting scary good. This model tells a real human voice from AI-generated speech.

- Audio is curated, preprocessed and augmented, then turned into Wav2Vec2 features
- I benchmarked SVM, logistic regression and deep learning classifiers on those features instead of guessing which would win
- **97.7% accuracy** after hyperparameter tuning
- Served through FastAPI: the model loads once per worker, inference runs in a thread pool, the queue is bounded, and audio length is capped so one huge file can't block everyone

---

#### 5. Automated Visual Quality Inspection

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Albumentations](https://img.shields.io/badge/Albumentations-CC0000?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Finds and locates defects in product images in real time.

- OpenCV preprocessing → Albumentations augmentation → transfer-learning CNNs
- **0.93 precision, 0.91 recall** (F1 ≈ 0.92), beating the classical computer-vision baseline it was compared against
- The decision threshold isn't the default 0.5. It's tuned on what actually costs more on a production line: a missed defect or a good part thrown away
- Runs as a Dockerized FastAPI service, with requests batched on a bounded queue for GPU inference

---

#### 6. Business Forecasting & Demand Prediction

![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-0467DF?style=flat-square)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

Forecasts revenue and demand, and flags anomalies in operational data before they turn into problems.

- Features built from time, location and events, then models trained and benchmarked against a baseline
- **Time-based validation only**, so the model never peeks at the future during training
- SHAP explains every forecast, so the business team can see *why*, not just *what*
- Treated like a production system: versioned models and features, a new model goes live only if it matches or beats the current one, and drift is monitored after release

---

### 📊 Data Science & Data Engineering

---

#### 7. Sales Decline Root-Cause Analysis & Forecasting

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-0467DF?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

Sales dropped. The question everyone asks is *why*, and "seasonality" is often the wrong answer.

- Sales are split into **trend, seasonality and structural change**, with statistical tests to tell a real decline from a normal seasonal dip
- LightGBM + SHAP measure how much each driver contributes: price, promotion, product, region and channel
- Prophet forecasts at about **9% MAPE**, validated on time-based splits with no leakage
- Everything lives in a Streamlit dashboard where you can drill down by product, region and channel

---

#### 8. Real-Time Data Pipeline & ETL Platform

![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Takes high-volume transactional data, cleans and aggregates it, and makes it ready for dashboards and ML models.

- Kafka topics → Spark streaming and batch → cleansing and validation → aggregation and enrichment → warehouse tables
- **At-least-once delivery with idempotent writes**, a deliberate choice over exactly-once: simpler to run, and unique keys make sure a retry never creates duplicates
- Bad records go to quarantine instead of failing the whole job, and data is partitioned by entity key

<details>
<summary><b>See the data flow</b></summary>

```mermaid
flowchart LR
    A["Source systems"] --> B["Kafka topics"]
    B --> C["Spark streaming / batch"]
    C --> D["Cleanse + validate"]
    D -->|bad records| Q["Quarantine"]
    D --> E["Aggregate + enrich"]
    E --> F["Warehouse tables"]
    F --> G["Dashboards + ML"]
```

</details>

---

### ⚙️ Automation

---

#### 9. Distributed Web Scraping Engine

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

A parallel scraper that crawled **100,000+ websites**.

- URLs go into a Redis work queue and are picked up by threaded Selenium workers, then validated, de-duplicated and stored. Failed URLs are retried
- **Atomic hand-off** means no two workers ever scrape the same site, and **lease-based ownership** puts work from a crashed worker back in the queue
- Built to run for days without falling over: bounded queues, page-load timeouts, browser sessions recycled after a set number of pages, and per-site backoff

---

#### 10. Multi-Agent Workflow Orchestration with n8n

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-555555?style=flat-square)

Agents without writing a full backend: a webhook comes in, the intent is detected, and the request goes to the right specialized OpenAI agent.

- Webhook → intent detection → agent routing → specialized agents → MongoDB memory → downstream action
- MongoDB keeps context across multi-step workflows, with versioned atomic updates so two steps never overwrite each other
- Event-ID de-duplication stops a retried webhook from running twice, and routing goes to reusable sub-workflows instead of copy-pasted ones

<details>
<summary><b>🧩 A few more things I've built</b></summary>
<br/>

- **IoT smart TV control.** Control Hisense and Fire TV devices over MQTT through a Python → ADB bridge, with a command queue per device, QoS 1 with command IDs so nothing runs twice, and a timeout on every ADB call
- **[MCP tutorial](https://mcp-tutorial-tan.vercel.app).** A hands-on walkthrough of the Model Context Protocol, the way I wish I had learned it

</details>

---

## 💼 Experience

| Role | Company | When |
|:--|:--|:--|
| Assistant Manager, Tech Development (AI/ML) | ECOS (India) Mobility & Hospitality Ltd. | Sep 2026 – now |
| AI/ML Engineer | Suffescom Solutions | Mar 2026 – Jun 2026 |
| Associate AI/ML Engineer | Eminence Internet Technology | Apr 2024 – Mar 2026 |
| Software Developer | Code Insects | Jan 2024 – Mar 2024 |
| Software Developer | Shine Dezign | Jun 2023 – Sep 2023 |

🎓 **B.Tech, Computer Science & Engineering**, Swami Vivekanand Institute of Engineering & Technology, Punjab (2020–2024) · CGPA 8.49

---

## 🧰 Tech I work with

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,django,flask,pytorch,tensorflow,sklearn,opencv&perline=8" />
<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,docker,aws,linux,git&perline=8" />

<br/><br/>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=for-the-badge)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-000000?style=for-the-badge)
![CrewAI](https://img.shields.io/badge/CrewAI-F55036?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-111111?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

</div>

<details>
<summary><b>Full list</b></summary>
<br/>

- **LLMs & agents:** LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, MCP, tool calling, text-to-SQL, prompt engineering, Ragas · OpenAI, Gemini, Claude, LLaMA
- **Fine-tuning:** SFT, LoRA, QLoRA, Hugging Face Transformers, BERT, T5
- **ML & data science:** PyTorch, TensorFlow, scikit-learn, XGBoost, LightGBM, Prophet, statsmodels, SHAP, Pandas, NumPy, Streamlit
- **Computer vision:** OpenCV, CNNs, transfer learning, Albumentations
- **Voice AI:** streaming STT / TTS, speech-to-speech, Whisper, Deepgram, ElevenLabs, Twilio, WebRTC
- **Data engineering:** PySpark, Apache Spark, Apache Kafka, ETL
- **Databases & vector stores:** PostgreSQL, MySQL, MongoDB, Redis, Neo4j, Pinecone, ChromaDB, Qdrant, FAISS
- **Backend & system design:** FastAPI, Flask, Django, AsyncIO, Celery, WebSockets · idempotency, distributed locking, caching, event-driven design
- **MLOps:** Docker, CI/CD, DVC, model versioning and monitoring, AWS (EC2, S3)
- **Automation:** n8n, Zapier, Zoho, Selenium, Playwright, Scrapy

</details>

---

## 🧭 How I like to build

- **Measure before optimizing.** I time every stage on its own. The slow part is rarely the one you'd guess
- **Give the LLM the least access possible.** Read-only users, scoped tools, parameterized queries
- **Assume everything gets retried.** Users double-tap, networks resend, webhooks fire twice. Idempotency keys and locks are not optional
- **A new model has to earn its spot.** It ships only if it beats the current one on a held-out set

## 🌱 Currently learning

Better LLM evaluation · cheaper inference (quantization, batching) · multimodal agents that work with voice and vision together

---

## 📊 GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Rohitkumarsony&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Rohitkumarsony&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />

<img src="https://streak-stats.demolab.com?user=Rohitkumarsony&theme=tokyonight&hide_border=true" />

</div>

---

<div align="center">

**Open to AI/ML engineering roles, LLM systems work and good problems to solve.**<br/>
The quickest way to reach me is [email](mailto:rohitkrsoni1999@gmail.com) or [LinkedIn](https://www.linkedin.com/in/rohit-kumar-0993ab232).

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" />

</div>
