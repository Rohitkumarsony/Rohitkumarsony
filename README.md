<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Rohit%20Kumar&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%2FML%20Engineer%20%C2%B7%20LLM%20Systems%20%C2%B7%20Agentic%20AI%20%C2%B7%20Voice%20AI&descAlignY=58&descSize=17&descColor=c4b5fd" />

<a href="https://rohitai.in">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=I+build+LLM+systems+that+hold+up+under+real+traffic;Agents+%C2%B7+RAG+%C2%B7+Voice+AI+%C2%B7+ML+%C2%B7+Spark+%26+Kafka;Measure+first%2C+then+optimize" />
</a>

<br/>

<a href="https://rohitai.in"><img src="https://img.shields.io/badge/Portfolio-rohitai.in-7c3aed?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/rohit-kumar-0993ab232"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://huggingface.co/rohitkumarai"><img src="https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /></a>
<a href="mailto:rohitkrsoni1999@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

---

## 👋 Hey, I'm Rohit

I'm an AI/ML engineer from Punjab, India, with about 3 years of building AI that real people use every day: agents that book and manage things, RAG search over large document sets, voice assistants you can talk to on a phone call, and the ML models and Spark/Kafka pipelines underneath.

I like the work that starts **after** the demo works. What happens when the same user sends two messages at once? What if two workers grab the same lock in a different order? Why did that reply take six seconds? How do you let an LLM query a database without trusting it with the database? Most of what I build is about answering those questions properly.

These days I lead AI/ML development on a multilingual agentic assistant that works over both chat and real-time voice.

> 🔒 Most of my production work lives in private repos. The projects below are described at a high level, with no client or internal details.

---

## 📈 A few numbers I'm proud of

<div align="center">

| | | |
|:--:|:--:|:--:|
| **100K+**<br/><sub>RAG queries served per day</sub> | **~70%**<br/><sub>faster average response time on an agentic assistant</sub> | **~12%**<br/><sub>accuracy gain from LoRA / QLoRA fine-tuning</sub> |
| **97.7%**<br/><sub>accuracy detecting deepfake audio</sub> | **0.93 / 0.91**<br/><sub>precision / recall on visual defect detection</sub> | **~9% MAPE**<br/><sub>on sales forecasts with leakage-free validation</sub> |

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

An assistant that lets people book, track and manage rides in their own language, by typing or just talking. Text and speech-to-speech run through the same pipeline: intent detection → memory load → role-based authorization → parameterized retrieval → sensitive-field filtering → response.

**🔐 Security**
- The LLM never gets the keys. It only outputs an intent and parameters, never SQL or credentials
- Data access is read-only through MCP tools, and what each role can see is decided on the server, not by the model

**🔁 Concurrency, race conditions & deadlocks**
- **Race conditions:** one user can send two messages at the same moment. Requests are processed in order per user, so two replies never fight over the same booking
- **Double bookings:** expiring Redis distributed locks plus an idempotency key on every request. A retried or duplicated request returns the first result instead of booking again
- **Deadlocks:** when a flow needs more than one lock, they are always taken in the same fixed order, so two requests can never wait on each other forever. Locks expire, so a crashed worker can't hold one forever either
- **Lost updates:** rolling summaries and chat history are written in background threads with per-session ordering, so concurrent messages never overwrite each other's summary
- **Resource limits:** bounded queues and connection pools, so a traffic spike slows things down instead of taking the service down

**⚡ Performance**
- Profiling the model, tools, database and context loading separately, then moving blocking work off the response path, brought the average response time down by about 70%
- Handles English, Hindi, Arabic, Spanish and more without separate flows

---

#### 2. AI Physics Tutor: Learning & Evaluation Engine

![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![GraphRAG](https://img.shields.io/badge/GraphRAG-018BFF?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Ragas](https://img.shields.io/badge/Ragas-FF6B35?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)

A tutor that teaches physics **from the student's own textbook** and cites the exact pages. It explains concepts, clears doubts, makes practice questions at three difficulty levels, runs NEET- and Olympiad-level tests, and helps with revision.

**📚 Answers only from the book**
- Each PDF is parsed page by page, stored in MySQL as the source of truth, embedded into Pinecone, and mapped as a book → chapter → topic → page graph in Neo4j

**🕸️ GraphRAG with Neo4j**
- Plain vector search finds text that *sounds* similar, but in physics the right answer often sits in the right chapter, not the closest paragraph
- So retrieval is **GraphRAG**: the Neo4j knowledge graph is searched by metadata first (book, chapter, topic, page) to find where the answer should come from
- That metadata then filters the Pinecone vector search, so semantic search only runs inside the right part of the book
- The result is more relevant context, fewer off-topic chunks, and page numbers that come straight from the graph for citations

**✅ Grounded answers**
- For each question: GraphRAG metadata lookup → filtered vector search → MCP fetches the full page text → the answer is generated from those pages only → a citation check runs before the student sees it. Unsupported claims get flagged
- The LLM never writes SQL. Every database call is a parameterized query

**🔁 Concurrency & race conditions**
- **Cache stampede:** when a popular question is asked by many students at once, only one request computes the answer. A Redis lock makes the rest wait for the cached result instead of all hitting the LLM together

**🧪 Quality**
- MCQs are graded automatically, and short answers against a rubric
- Ragas (faithfulness, context precision) runs on a fixed test set before every release. No release without passing evaluation

---

#### 3. Voice Appointment Booking Agent for Healthcare

![LangGraph](https://img.shields.io/badge/LangGraph-6933FF?style=flat-square)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=flat-square&logoColor=black)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0081CB?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

A phone agent that picks up the call and books, reschedules or cancels appointments, like a receptionist who never puts you on hold. The call flow: streaming speech-to-text → intent → patient verification → symptom-to-specialty search → fuzzy record match → slot hold and read-back → database update → SMS confirmation.

**🩺 Getting it right**
- Describe what's wrong, and BGE embeddings in FAISS match it to the right specialty
- Speech-to-text gets names wrong, so names are fuzzy-matched with RapidFuzz. A record only changes above a confidence threshold *and* after reading it back to the caller. Otherwise the agent asks a clarifying question
- Urgent phrases transfer the call to staff, freed slots go to a waitlist, and patient details are masked in logs

**🔁 Concurrency & race conditions**
- **Two callers, one slot:** a Redis hold reserves the slot while the caller confirms, so no one else can take it mid-call
- **Last line of defence:** a unique (doctor, slot start) constraint in PostgreSQL. Even if two requests get past the hold together, the database accepts only one
- **Duplicate webhooks:** telephony and SMS providers retry. Webhook handling is idempotent, so a retry never books or cancels twice

---

### 🧠 Machine Learning & Deep Learning

---

#### 4. Demand Forecasting & Anomaly Detection at Scale

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-0467DF?style=flat-square)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

Forecasts revenue and demand from high-volume transaction data, and flags anomalies before they turn into problems.

**🗄️ Data at scale with Apache Spark & Kafka**
- Transactions stream in through **Apache Kafka** and go through a 4-stage **PySpark** pipeline: ingestion → cleansing → validation → aggregation
- Writes are idempotent with unique keys, so a Kafka redelivery never double-counts a transaction. Bad records are quarantined instead of failing the whole job
- Data is partitioned by entity key, so records for the same entity are processed together and in order

**🧠 Modelling**
- Features built from time, location and events, then LightGBM, Prophet and statsmodels benchmarked against a simple baseline
- **Time-based validation only**, so the model never sees the future during training
- Anomaly detection on top of the forecasts catches unusual spikes and drops
- SHAP explains every forecast, so the business team can see *why*, not just *what*

**🚢 Production**
- Scheduled batch inference, with results served through a dashboard and an API
- Models and features are versioned. A new model goes live only if it matches or beats the current one, and drift is monitored after release

---

#### 5. Deepfake Audio Detection

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Wav2Vec2](https://img.shields.io/badge/Wav2Vec2-FFD21E?style=flat-square&logoColor=black)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

Voice cloning is getting scary good. This model tells a real human voice from AI-generated speech.

**🧠 Approach**
- Audio is curated, cleaned and augmented, then passed through Wav2Vec2 to get dense speech embeddings
- I benchmarked SVM, logistic regression and deep learning classifiers on those embeddings instead of guessing which would win, then tuned the best one
- **97.7% accuracy** after hyperparameter tuning

**🔁 Serving under load**
- The model loads once per worker, not once per request
- Inference runs in a thread pool, so slow audio never blocks the API's event loop
- A bounded queue applies backpressure: under heavy traffic, new requests wait or get a clear "busy" response instead of crashing the server
- Audio length is capped, so one huge file can't starve everyone else

---

#### 6. Automated Visual Quality Inspection

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Albumentations](https://img.shields.io/badge/Albumentations-CC0000?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Finds and locates defects in product images in real time.

**🧠 Approach**
- OpenCV preprocessing → Albumentations augmentation → transfer-learning CNNs
- Compared against a classical computer-vision baseline using precision, recall and confusion matrices, not just accuracy
- **0.93 precision, 0.91 recall** (F1 ≈ 0.92), beating the baseline
- The decision threshold isn't the default 0.5. It's tuned on what actually costs more on a production line: a missed defect or a good part thrown away

**🔁 Serving under load**
- Runs as a Dockerized FastAPI service
- Incoming images are collected on a bounded queue and sent to the GPU in batches. That gives much better throughput than one image at a time, and the bound stops memory from blowing up during a spike

---

### 📊 Data Science

---

#### 7. Sales Decline Root-Cause Analysis & Forecasting

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-0467DF?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

Sales dropped. The question everyone asks is *why*, and "seasonality" is often the wrong answer.

**🔍 Finding the real cause**
- Started with EDA and data-quality checks, because a "decline" is sometimes just missing data
- Split sales into **trend, seasonality and structural change**, then used statistical tests to tell a real decline from a normal seasonal dip
- Located declines by product, region and channel

**📐 Measuring the drivers**
- LightGBM + SHAP measure how much each of 5 drivers contributes: price, promotion, product, region and channel
- So the answer is never just "sales are down". It's which driver, where, and by how much

**🔮 Forecasting**
- Prophet forecasts at about **9% MAPE**
- Validation uses time-based splits only, with no leakage from future data
- Everything lives in a Streamlit dashboard where you can drill down by product, region and channel

---

#### 8. Real-Time Data Pipeline & ETL Platform

![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Takes high-volume operational and transaction data, cleans and aggregates it, and publishes analytics-ready datasets for dashboards and ML models.

**🗄️ How data flows**
- Source systems → **Apache Kafka** topics → **Spark** streaming and batch jobs (PySpark) → cleansing and validation → aggregation and enrichment → warehouse tables → BI and ML

**🔁 Correctness under retries**
- **At-least-once delivery with idempotent writes**, a deliberate choice over exactly-once: simpler to run, and unique keys make sure a redelivered message never creates a duplicate row
- Partitioning by entity key keeps all events for one entity on the same partition, so they are processed in order
- Bad records go to a quarantine table instead of failing the whole job, so one broken row doesn't stop a night's run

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

- URLs go into a Redis work queue, are picked up by threaded and multiprocess Selenium workers, then validated, de-duplicated and stored. Failed URLs are retried
- **Race conditions:** an atomic queue hand-off means no two workers ever scrape the same site
- **Crashed workers:** lease-based ownership. If a worker dies mid-job, its lease expires and the work goes back in the queue instead of being lost or stuck forever
- Built to run for days without falling over: bounded queues, page-load timeouts, browser sessions recycled after a set number of pages, and per-site backoff

---

#### 10. Multi-Agent Workflow Orchestration with n8n

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-555555?style=flat-square)

Agents without writing a full backend: a webhook comes in, the intent is detected, and the request goes to the right specialized OpenAI agent.

- Webhook → intent detection → agent routing → specialized agents → MongoDB memory → downstream action
- **Race conditions:** MongoDB keeps context across multi-step workflows with versioned atomic updates, so two steps running at once never overwrite each other's state
- **Duplicate events:** event-ID de-duplication stops a retried webhook from running twice
- Routing goes to reusable sub-workflows instead of copy-pasted ones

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
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![GraphRAG](https://img.shields.io/badge/GraphRAG-018BFF?style=for-the-badge)

<sub><b>VECTOR DATABASES</b></sub><br/>
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge)
![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0081CB?style=for-the-badge)

<sub><b>BIG DATA, CONCURRENCY & EVENT-DRIVEN SYSTEMS</b></sub><br/>
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![AsyncIO](https://img.shields.io/badge/AsyncIO-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Multithreading](https://img.shields.io/badge/Multithreading-555555?style=for-the-badge)
![Multiprocessing](https://img.shields.io/badge/Multiprocessing-555555?style=for-the-badge)
![Background Jobs](https://img.shields.io/badge/Background%20Jobs-555555?style=for-the-badge)
![Job Scheduling](https://img.shields.io/badge/Job%20Scheduling-555555?style=for-the-badge)

<sub><b>AUTOMATION</b></sub><br/>
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Langflow](https://img.shields.io/badge/Langflow-7528FC?style=for-the-badge)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)
![Zoho](https://img.shields.io/badge/Zoho-E42527?style=for-the-badge&logo=zoho&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium%20WebDriver-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-60A839?style=for-the-badge)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

<details>
<summary><b>Full list</b></summary>
<br/>

- **LLMs & agents:** LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, MCP, tool calling, text-to-SQL, prompt engineering · OpenAI, Gemini, Claude, LLaMA
- **Retrieval:** RAG, GraphRAG (Neo4j knowledge graphs), metadata-filtered vector search, embeddings
- **LLM evaluation & observability:** Ragas, LangSmith
- **Fine-tuning:** SFT, LoRA, QLoRA, Hugging Face Transformers, BERT, T5
- **ML & data science:** PyTorch, TensorFlow, scikit-learn, XGBoost, LightGBM, Prophet, statsmodels, SHAP, Pandas, NumPy, Streamlit
- **Computer vision:** OpenCV, CNNs, transfer learning, Albumentations
- **Voice AI:** streaming STT / TTS, speech-to-speech, Whisper, Deepgram, ElevenLabs, Twilio, WebRTC
- **Big data & streaming:** PySpark, Apache Spark, Apache Kafka, ETL pipelines
- **Vector databases:** Pinecone, Qdrant, ChromaDB, Milvus, pgvector, FAISS
- **Databases:** PostgreSQL, MySQL, MongoDB, Redis, Neo4j
- **Backend:** FastAPI, Flask, Django, REST APIs, WebSockets
- **Concurrency & background processing:** multithreading, multiprocessing, AsyncIO, thread pools, Celery workers, background jobs, job scheduling, bounded queues and backpressure
- **System design:** event-driven architecture (Kafka), idempotency, distributed locking, deadlock prevention, race-condition handling, caching, retries with backoff
- **MLOps:** Docker, CI/CD, DVC, model versioning and monitoring, AWS (EC2, S3)
- **Workflow automation:** n8n, Langflow, Zapier, Zoho
- **Browser automation & scraping:** Playwright, Selenium WebDriver, Scrapy, BeautifulSoup

</details>

---

## 🧭 How I like to build

- **Measure before optimizing.** I time every stage on its own. The slow part is rarely the one you'd guess
- **Give the LLM the least access possible.** Read-only users, scoped tools, parameterized queries
- **Assume everything runs twice, at the same time.** Users double-tap, networks resend, webhooks fire twice, workers crash mid-job. Idempotency keys, ordered processing, fixed lock order and expiring locks are not optional
- **A new model has to earn its spot.** It ships only if it beats the current one on a held-out set

---

<div align="center">

**Open to AI/ML engineering roles, LLM systems work and good problems to solve.**<br/>
The quickest way to reach me is [email](mailto:rohitkrsoni1999@gmail.com) or [LinkedIn](https://www.linkedin.com/in/rohit-kumar-0993ab232).

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" />

</div>
