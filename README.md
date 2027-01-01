![Pratyush Kumar — Machine learning and LLM agents](assets/profile.svg)

# Hi, I’m Pratyush Kumar.

**Senior Member of Technical Staff, Machine Learning at Salesforce · IIT (ISM) Dhanbad**

I build LLM agents and the platforms behind them. On Salesforce’s AutoML team, my work spans conversational data science, agent harnesses, tabular in-context prediction, distributed clustering and production model observability. I also build independent tools for visual explanations, mobile coaching and audio analysis.

**[Portfolio](https://pratyushsetu28.github.io/pratyushsetu28/)** · [LinkedIn](https://www.linkedin.com/in/pratyush-kumar-97a11216a/) · [Email](mailto:pratyushsetu28@gmail.com)

## Professional experience

### Salesforce · July 2021–present

**Senior Member of Technical Staff, Machine Learning · July 2025–present**

- Build VDS (Virtual Data Scientist): a conversational agent for profiling data, forecasting, deep analysis and predictive modeling. Work with Research to bring forecasting and analysis into production with evaluation, scaling and guardrails.
- Own TabICL-based prediction from design through rollout, using in-context learning on tabular datasets.
- Contribute to the agent harness: planning, tool routing, schema validation, sandboxed execution, state, retries and cost controls. Build an ML model-building agent on it, covering problem framing, leakage checks and AutoML orchestration.
- Scale K-Means and HDBSCAN with distributed execution and parameter selection; build ML observability with Spark Streaming, Kafka and RDS to track accuracy, stability, drift and fairness.

**Member of Technical Staff · November 2022–July 2025**

Built an LLM-assisted appointment-booking agent, a Stern–Brocot-tree waitlist algorithm with Redis/HBase caching, and pull-based delivery for 60,000+ eligible appointment subscribers.

**Associate Member of Technical Staff · July 2021–October 2022**

Shipped AWS Chime video-call support and wrote about language-based appointment orchestration.

### Amazon · Software Development Intern · May–July 2020

Benchmarked embedded databases for a WORM architecture and built a RocksDB/LevelDB read path that reduced retrieval latency by 2× while supporting modifications.

These experience summaries describe my professional work; the repositories below are independent public projects.

## Selected public projects

| Project | What it does | Engineering focus |
| --- | --- | --- |
| [Soul Gen](https://github.com/pratyushsetu28/soul-gen) | Turns structured stories into narrated, drawn visual explanations | Python, Pydantic, Remotion, scene contracts and local voice tooling |
| [Praana](https://github.com/pratyushsetu28/praana) | Connects a daily breathing and meditation plan with practice and reflection | React Native, Expo, native pose detection, TTS, Supabase OAuth |
| [Song Help](https://github.com/pratyushsetu28/song-help) | Browser recording, pitch/rhythm analysis and accompaniment exploration | Web Audio, TypeScript, React, Three.js |
| [Algo Trading System](https://github.com/pratyushsetu28/algo-trading-system) | Local research dashboard with signal aggregation and optional LLM integrations | Django, Python, Ollama / Anthropic adapters, paper mode |
| [CPR Backtesting](https://github.com/pratyushsetu28/cpr-backtesting) | Offline strategy simulations with explicit execution and cost assumptions | Python, Pandas, time-series research |
| [Interview Scheduling](https://github.com/pratyushsetu28/interview-scheduling-public) | Constraint-based scheduling prototype, published as a sanitized source snapshot | Java, Quarkus, OptaPlanner |

### Earlier ML experiments

[Multimodal emotion classification](https://github.com/pratyushsetu28/ContextAwareWorkEmbeddings) and [multimodal sentiment experiments](https://github.com/pratyushsetu28/multinomial-sentiment) explore image/text CNNs, frozen fastText vectors and score fusion. [Customer churn](https://github.com/pratyushsetu28/customer_churn) connects scikit-learn experiments to a Django model registry and prediction API. Their READMEs explain the checked-in architecture and legacy run requirements.

## Technical focus

| Area | Tools and topics |
| --- | --- |
| LLMs & agents | Agent harnesses, tool calling, RAG, in-context learning, evaluation, guardrails |
| Machine learning | AutoML, forecasting, K-Means, HDBSCAN, feature engineering, model ranking, drift and fairness |
| Data & systems | Spark, Kafka, Redis, HBase, RDS, RocksDB, LevelDB, distributed systems |
| Engineering | Java, Python, C++, SQL, AWS, Docker, Kubernetes, CI/CD, observability |

## Education & achievements

**B.Tech, Computer Science and Engineering · IIT (ISM) Dhanbad · 2017–2021 · GPA 9.13/10**

- Global rank **1**, CodeChef Long Challenge, Division A (2020; 10,000+ participants).
- Global rank **9**, HackerEarth March Circuits (2020; 9,952 participants).
- Qualified for the ICPC Asia Amritapuri Double-site Regional Contest (2020).
- Top 10 in two Salesforce hackathons (2022): a Slack/Scheduler integration and an accessibility-testing game.

Outside engineering: sketching, singing, badminton, football and reading research papers.

Project documentation records setup, architecture and verification limits. Device-dependent features and optional integrations require their own environment; research repositories do not claim live trading performance.

## Portfolio website

The [personal site](https://pratyushsetu28.github.io/pratyushsetu28/) uses a compact, chronological layout inspired by [Andrej Karpathy’s website](https://karpathy.ai/). It is plain HTML and CSS, with original SVG project illustrations and no build dependencies.

```sh
git clone https://github.com/pratyushsetu28/pratyushsetu28.git
cd pratyushsetu28
python3 -m http.server 8000 --directory docs
```

Open `http://localhost:8000`. Edit `docs/index.html` for content, `docs/style.css` for presentation, and `docs/assets/` for the header image and project illustrations. GitHub Pages publishes the `docs/` directory from `main`.
