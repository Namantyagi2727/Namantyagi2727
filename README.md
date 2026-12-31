![Boarding pass for Naman Tyagi, Software Engineer, flying Delhi to New York.](assets/boarding-pass.svg)

I'm Naman Tyagi, a software engineer working across applied AI and machine learning, LLM systems, computer vision, and cloud.

**Software Engineer · Applied AI & Machine Learning · LLM Systems, Computer Vision & Cloud**\
MS in Computer Science, NYU Tandon (May 2026) · Brooklyn, NY

[Portfolio](https://www.namantyagi.dev) · [LinkedIn](https://www.linkedin.com/in/naman-tyagi-nt2727) · [Email](mailto:namantyagi2727@gmail.com) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=JNOaY9YAAAAJ)

## Selected builds

### [Prism](https://github.com/Namantyagi2727/prism) — LLM gateway
A self-hosted gateway putting OpenAI, Anthropic, and local Ollama models behind one OpenAI-compatible endpoint, with hand-rolled circuit-breaker failover, PII/prompt-injection guardrails, caching, and cost tracking. With Ollama unreachable in a two-minute local load test, 164 of 165 fast-model requests were still answered by a mock provider: one machine, not production.
`FastAPI · PostgreSQL · Redis · Docker · Prometheus/Grafana/OpenTelemetry` · [project page](https://namantyagi2727.github.io/prism/)

### [RAGBase](https://github.com/Namantyagi2727/ragbase) — local RAG, with a fair test of agents
Retrieval-augmented generation (RAG) over your own PDFs, Word files, spreadsheets, and images, fully local, with cited answers. I also tested whether AI agents are worth it: on 80 locked questions with three local models, an agent got fewer answers right than a single search, and a multi-agent team wasn't clearly better and took 4 to 5.5 times as long.
`Python · LangChain · LangGraph · FAISS · Ollama` · [results](https://namantyagi2727.github.io/ragbase/#results)

### [ConTicx](https://github.com/Namantyagi2727/ConTicx) — ticket booking and payments
Server-side pricing, 10-minute atomic Redis inventory holds, and Stripe checkout with signed webhooks, in test mode only. In a spike test, 15 concurrent requests for 10 tickets produced exactly 10 orders.
`Next.js · TypeScript · Redis · PostgreSQL · Stripe` · [demo of the older version](https://conticx.vercel.app)

### [Immune Cell Population Analysis](https://github.com/Namantyagi2727/teiko-cell-population-analysis) — Teiko take-home
A reproducible pipeline and dashboard for the assignment's cell-count dataset, comparing responders and non-responders with Mann-Whitney U, Benjamini-Hochberg FDR, and effect sizes — a null result, reported as one. 15 pytest tests run in CI.
`Python · pandas · SQLite · Streamlit` · [live dashboard](https://teiko-cell-population-analysis-dashboard.streamlit.app/)

### [Airspace Congestion Monitoring](https://github.com/Namantyagi2727/airspace-congestion-monitoring) — real-time streaming pipeline
Kafka ingestion of live OpenSky flight data, Spark Structured Streaming risk scoring over sliding windows, and InfluxDB, MongoDB, and a Streamlit dashboard downstream. Load-tested on a ~475,000-record generated historical dataset.
`Apache Spark · Kafka · InfluxDB · MongoDB · Python` · [upstream repo](https://github.com/Sanyuktatuti/airspace-congestion-monitoring)

### [BlockGuard](https://github.com/Namantyagi2727/BlockGuard) — smart-contract analysis
Runs Slither on Solidity contracts, ranks findings by severity, and summarizes them with a local FLAN-T5 model; a second tab forecasts next-block Ethereum base fees with a PyTorch GRU.
`Python · Slither · Hugging Face Transformers · PyTorch · Streamlit`

## Hackathons

### [Elsewhere](https://github.com/arnabd1999/Hackathon-elsewhere) — 1st Place Overall, [Ground Truth: The Live Agents Hackathon](https://ground-truth-you-hack.devpost.com/) (You.com), Nov 2026
Finds the real companies that already tried a startup idea, in its own industry and others, and checks whether each is alive today, with every quote matched against its source page (82% found verbatim across two recorded demo runs). I connected the frontend to the backend for live search, replays, and deep dives. Listed as the winner in You.com's [awesome-you](https://github.com/youdotcom-oss/awesome-you#ground-truth-the-live-agents-hackathon).
`Python · FastAPI · You.com APIs · JavaScript` · [live demo](https://elsewhere-8t65.onrender.com) · [video](https://youtu.be/t6nW4qDTuVg) · [Devpost](https://devpost.com/software/elsewhere-of2s16)

### [Shadow Market](https://github.com/Namantyagi2727/shadow-market) — Gemini 4 NYC Hackathon, Nov 2026
A live pitch room: one laptop listens to the judges while six specialist agents research the pitch, and the founder's laptop gets an answer card for each judge question, about 5 seconds after it's asked in live tests with venue noise. I built the backend: pitch-end detection, verified judge questions, and the answer cards.
`Python · Gemini · Speech-to-text` · [video](https://youtu.be/J-CM9RrJbDA)

### [TrustGate](https://github.com/arnabdas1999/TrustGate) — Toggle Wars (Flagsmith), Nov 2026
Finds which feature-flag change broke an AI agent by replaying the release in a sandbox, then reverts only that flag after a human approves the exact fix. 12 of 12 automated eval runs named the right culprit. I built the approval gate, the repair-and-verify orchestrator, and local-model support; Arnab built the eval benchmark.
`Python · Flagsmith · Ollama · MCP` · [video](https://youtu.be/auRecGqIVq4)

## Experience

**Backend AI Engineer — Stealth** · Sep 2026 – present\
Lead a backend team's day-to-day work on a Django REST platform: reviewing and merging teammates' work, making CI test every pull request (223 tests), API and data fixes, and the company's DNS and email migration.

**Computer Vision Researcher — FAMS Lab, NYU Tandon** · Sep 2025 – present\
Real-time detection and localization of kidney stones in microscopic-camera video, from preprocessing to live-stream inference. Involved through NYU's Vertically Integrated Projects program since Fall 2025; Volunteer Research Assistant since September 2026.

**Software Engineer — NYU Office of Faculty Affairs** · Jan – Aug 2026\
Contributed to a team-built Django REST Framework and PostgreSQL platform: APIs, Celery Beat approval workflows, an Excel importer with integration tests, AI document classification across AWS S3 and Azure Blob Storage, and a LangChain/FAISS RAG chatbot for policy search.

**Software Engineer Intern (AI & Power BI) — Mast-Jägermeister US** · Jun – Aug 2025\
Built an Azure-connected RAG application (LangChain, FAISS) for searching 1,000+ internal documents, plus Power BI Q&A semantic models.

Earlier: part-time AI researcher at the University of Essex (NLP) and Global Technical Support Engineer at Ciena.

## Publications

- **Journal article** — [A Pilot Study of a Gamified CBT-Based Digital Approach for Body Image Distress and Appearance-Related Concerns](https://doi.org/10.1155/hbe2/8902875), *Human Behavior and Emerging Technologies* (Wiley/Hindawi), 2026
- **Conference paper** — [Impact of Colour Image and Skeleton Plotting on Sign Language Recognition Using CNNs](https://ieeexplore.ieee.org/document/10463239), IEEE Confluence, 2024
- **Book chapter** — [Decentralized Smart Cities: Enhancing Urban Living Through IoT, Metaverse, and Blockchain Integration](https://www.cambridgescholars.com/product/978-1-0364-6498-1/), Cambridge Scholars Publishing, 2025
- **Book chapter** — [Case Study on Ethical AI-Based Decision-Making in E-Commerce Industrial Sector: Insights on McDonald's and Deliveroo](https://doi.org/10.1002/9781394275311.ch12), Wiley, 2025

## Tools

`Python · TypeScript · SQL`
`PyTorch · OpenCV · LangChain · FAISS · Hugging Face`
`Django REST Framework · FastAPI · Next.js · PostgreSQL · Redis`
`AWS · Azure · Docker · Kafka · Spark`
`Prometheus · Grafana · OpenTelemetry`

## Outside the work

Outside work, I'm usually making tea, watching F1, gaming, or training.

---

More detail — diagrams, dashboards, case studies — lives on [my portfolio](https://www.namantyagi.dev). Otherwise, [say hi](mailto:namantyagi2727@gmail.com).
