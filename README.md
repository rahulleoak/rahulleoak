<!--
  HOW TO USE: create a PUBLIC repo named exactly `rahulleoak` on GitHub,
  add this file as README.md, and it shows at the top of github.com/rahulleoak.
  Replace the [repo-link] placeholders with each project's repo (or remove the
  link if the code is private), then delete these comments.
-->

# Hi, I'm Rahul 👋

**Software engineer in Seattle: backend, distributed systems and applied ML.**
I build real-time and event-driven backends, data pipelines on AWS, and research tooling for evaluating ML models.

- 🔧 Building the **WebRTC signaling backend** at **IpserLabs** (Java · Spring Boot · WebSockets · Janus SFU)
- 🎓 MS in Computer Science, **Northeastern University** (GPA 3.91, Dec 2025)
- 🎯 Open to **backend / infrastructure** and **applied ML** roles
- 📫 [rahulleoak@gmail.com](mailto:rahulleoak@gmail.com) · [LinkedIn](https://linkedin.com/in/rahulleoak) · [Portfolio](https://rahulleoak.github.io/portfolio/)

---

### 🚀 Featured work

**🎵 [Distributed Music Service on AWS]([repo-link])** · `Go` `Java` `DynamoDB` `Kafka` `RabbitMQ` `AWS ELB`
Sustained **2,255 req/s** in load tests through DynamoDB partition design and load balancing. After benchmarking Kafka against RabbitMQ, I moved writes to an event-driven design, which raised peak throughput **172%** over the synchronous baseline.

**📈 [Stock Market Sentiment Signal Generator]([repo-link])** · `Python` `PySpark` `FinBERT` `AWS EMR` `S3` `DynamoDB`
A PySpark pipeline on EMR that scores social media posts with FinBERT and turns them into trading signals, back-tested on NASDAQ history.

**♠️ [OffSuite](https://github.com/rahulleoak/poker-tracker)** · `React 19` `Supabase` `PostgreSQL` `Tailwind`
An offline-first tracker used by a live home game. It has a two-tier multi-currency settlement engine (local "banks", then cross-border legs at live FX rates) and fuzzy player-identity resolution. The domain logic has 103 unit tests.

**🔬 AI research (papers in preparation)** · `PyTorch` `Hugging Face` `scikit-learn`
- **Semantic drift in LLMs:** scored 4,817 paraphrase pairs with a composite drift metric. Iterative paraphrasing compounds to **227% cumulative drift**, which standard benchmarks miss.
- **Medical computer vision:** benchmarked deep learning models on 3,103 mammograms, reaching **0.82 ROC-AUC** with patient-level splits to avoid data leakage.

---

### 💼 Experience

| Role | What I did |
|---|---|
| **Software Engineer**, IpserLabs · *Jan 2025 – present* | WebRTC signaling over WebSockets (SDP/ICE, multi-room). Fixed multi-threaded socket deadlocks, which **cut signaling latency 40%**. Integrated Janus as an SFU so rooms scale horizontally. |
| **Graduate TA**, Northeastern · *Aug 2024 – Dec 2025* | Mentored 80+ students in Program Design Paradigms and Algorithms; ran code reviews. |
| **SWE Intern**, Shopmatic (Singapore) · *2020 – 2021* | ETL pipelines on AWS Glue and Lambda for inventory and supply-chain data. Shipped Google Spot integrations to 70+ merchants. |
| **SWE Intern**, Kofluence (Bangalore) · *2020 – 2021* | Flask microservice for brand–influencer matching, **+20% throughput**. |

---

### 🛠️ Tech

**Languages:** Java · Go · Python · JavaScript · SQL · Bash
**Backend:** Spring Boot · Flask · REST · microservices · WebSockets · WebRTC / Janus · Kafka · RabbitMQ
**Cloud & data:** AWS (EC2, S3, Lambda, Glue, EMR, DynamoDB, ELB) · Docker · Kubernetes · Spark · ETL
**ML / NLP:** PyTorch · Hugging Face Transformers · scikit-learn · FinBERT · LLM evaluation · computer vision
**Data stores & tools:** PostgreSQL · MySQL · MongoDB · Redis · Supabase · React · Node.js · GitHub Actions

---

<sub>Older coursework and experiments are further down. The projects above best represent what I work on now.</sub>
