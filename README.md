<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,100:1E90FF&height=120&section=header&text=Dakshraj%20Singh%20Chandawat&fontSize=34&fontColor=ffffff&fontAlignY=50" alt="Dakshraj Singh Chandawat" />

### Forward Deployed Engineering &nbsp;·&nbsp; Analytics Engineering &nbsp;·&nbsp; Data &amp; GenAI Analytics

BCA (AI/ML) student at Alliance University, Bengaluru &nbsp;·&nbsp; Class of 2027<br/>
I turn messy real-world data into deployed, benchmarked tools, and I publish the numbers, including where they fall short.

<a href="https://www.linkedin.com/in/dakshraj-singh-chandawat-0a6349314"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:dakshrajkurki@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/DakshrajKurki?tab=repositories"><img src="https://img.shields.io/badge/All_Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="All projects" /></a>
<img src="https://komarev.com/ghpvc/?username=DakshrajKurki&style=for-the-badge&color=1E90FF&label=Profile+views" alt="Profile views" />

[At a glance](#at-a-glance) &nbsp;|&nbsp; [Featured projects](#featured-projects) &nbsp;|&nbsp; [More work](#more-work) &nbsp;|&nbsp; [Hackathons](#hackathons-and-programs) &nbsp;|&nbsp; [Tech stack](#tech-stack) &nbsp;|&nbsp; [Contact](#contact)

</div>

<br/>

## At a glance

| | |
|---|---|
| **Education** | BCA (AI/ML) · Alliance University, Bengaluru · Class of 2027 |
| **Focus areas** | Forward Deployed Engineering · Analytics Engineering · Data Analytics · GenAI-powered Analytics |
| **Currently** | Building data-onboarding and LLM-safety tools ([OnboardIQ](https://github.com/DakshrajKurki/onboardiq), [sql-guard](https://github.com/DakshrajKurki/sql-guard)) |
| **Problem solving** | 750+ problems solved on [LeetCode](https://leetcode.com/u/DakshrajKurki/) and [HackerRank](https://www.hackerrank.com/profile/dakshrajkurki) |
| **Certified by** | IBM · Microsoft · Google · NVIDIA |
| **Open to** | Jan–Jun 2027 internship with PPO, and fresher roles from May 2027: FDE, Analytics Engineer, Data / GenAI Analyst |

### Selected results

| **95.1%** | **50 / 50** | **25.2% → 0.6%** | **0.84** |
|:---:|:---:|:---:|:---:|
| OnboardIQ column-mapping accuracy on 50 held-out messy files | adversarial SQL queries blocked by sql-guard, with 0 of 30 false positives | columns needing human review on a customer's second file (OnboardIQ memory) | ROC-AUC of the AquaSense flood-risk model |

<br/>

## Featured projects

| Project | What it does | Stack | Highlights |
|---|---|---|---|
| **[OnboardIQ](https://github.com/DakshrajKurki/onboardiq)** <br/> Flagship, Dec 2026 | Maps any customer's messy spreadsheet (title rows, two-row headers, lakh/crore amounts) to a clean target schema, with a human approving every fix | Python · FastAPI · Polars · Next.js · MCP · dbt | 95.1% top-1 accuracy on 50 held-out files; 74.8% auto-applied at 98.8% precision; exports a dbt project and data contract · [Live demo](https://onboardiq-smoky.vercel.app) |
| **[sql-guard](https://github.com/DakshrajKurki/sql-guard)** <br/> Open-source library, Dec 2026 | Validates LLM-generated SQL against a YAML policy before it runs: allow, rewrite or block, with feedback the model can fix | Python · sqlglot · DuckDB · Postgres · Pyodide | 50/50 adversarial queries blocked, 0/30 false positives, ~1.3 ms per query, 87 tests · [Playground](https://dakshrajkurki.github.io/sql-guard/) |
| **[Freeze-Risk Guardian](https://github.com/DakshrajKurki/Freeze-Risk-Guardian)** <br/> Razorpay AI Buildathon 2026, AI Risk Manager track | Predicts compliance-driven merchant account freezes before they happen and explains in plain language what to fix | Python · Flask · scikit-learn · Groq LLM | Random Forest on 6,000 merchant snapshots; cut flagged accounts from 97.8% to a reviewable top 15%; fairness audit, LLM explanations |
| **[AquaSense](https://github.com/DakshrajKurki/AquaSense)** <br/> BCA Capstone, team lead | AI flood early-warning system for Bengaluru that scores 18 flood-prone BBMP zones every hour | XGBoost · FastAPI · React · Python | Calibrated model, 48 h forecast, English and Kannada advisories, ROC-AUC 0.84 with 66% recall on high-risk hours |
| **[DuoMind](https://github.com/DakshrajKurki/DUOMIND---TWIN-AI-SYSTEM)** <br/> GATEWAYS 2026, Team XYNOVA | A personal Decision Twin that learns your goals and decision style and recommends with evidence | JavaScript · Gemini API · Vercel | 1,000 Monte-Carlo futures simulated per option · [Live demo](https://duomind-steel.vercel.app) |
| **[TrustLens](https://github.com/DakshrajKurki/SIH2026-MAC-AND-CHEESE)** <br/> Smart India Hackathon 2026, SIH26228 | Integrity-assurance dashboard for multi-contributor computer-vision pipelines | JavaScript · WebCrypto SHA-256 | Cryptographically audits training data, model parameters, drift and inference outputs |
| **[Monetrax](https://github.com/DakshrajKurki/monetrax)** <br/> AI-native AML command center | Financial-crime investigation workspace with an AI copilot called Risky | Three.js · GenAI · FinCrime / AML | Investigates suspicious activity, drafts SAR narratives, maps entity networks on a 3D globe |
| **[RepoLens AI](https://github.com/DakshrajKurki/Gen-AI-Mini-Assessment)** <br/> Local GitHub repository code explainer | Paste a GitHub URL and a local open-source LLM explains the project in plain language | Streamlit · FastAPI · Ollama · Qwen 2.5 | Clones the repo, picks the important files, runs fully locally |

<br/>

## More work

<details open>
<summary><b>Data Analytics and Business Intelligence</b></summary>
<br/>

| Project | What it shows | Stack |
|---|---|---|
| [E-commerce Delivery and Customer Analytics](https://github.com/DakshrajKurki/SQL-ecommerce-analytics) | ~100K Olist orders modelled in SQL: late orders are 6.7% of orders but ~28% of 1–2 star reviews; 3% repeat rate | SQL · DuckDB · Python |
| [Sales Prediction from Ad Spend](https://github.com/DakshrajKurki/Sales-Prediction-using-Advertising-Dataset---project) | Regression models comparing TV/Radio/Newspaper impact, Gradient Boosting R² **0.98** | Python · scikit-learn |
| [Business Analytics with Power BI](https://github.com/DakshrajKurki/Assignment-Business-analytics) | Multi-source data modelling, Power Query cleaning, interactive dashboards | Power BI · DAX · MySQL |
| [Carbon Credit Marketplace, Green Ledgers](https://github.com/DakshrajKurki/Carbon-Marketplace-Simulation-Website-1M1B-) | Analysis of 5,000 carbon trades, Tableau dashboard and simulator website (1M1B internship) | Tableau · JS |
| [Video Game Sales Analysis](https://github.com/DakshrajKurki/SDS---Assignment-) | 40 years of sales by genre, platform, publisher and region | pandas · Seaborn |
| [Boston Housing Statistics](https://github.com/DakshrajKurki/Coursera---stats) | Hypothesis testing: t-test, ANOVA, correlation, regression (IBM / Coursera) | SciPy · statsmodels |

</details>

<details>
<summary><b>Machine Learning and NLP</b></summary>
<br/>

| Project | What it shows | Stack |
|---|---|---|
| [Tourism Review Sentiment Analysis](https://github.com/DakshrajKurki/Tourism-Review-Sentiment-Analysis---NLP-) | 20k TripAdvisor reviews, 4 models compared, best **85.8%** accuracy | NLTK · scikit-learn |
| [Heart Disease Prediction](https://github.com/DakshrajKurki/IDS-assignment---2) | Logistic Regression on 319k health records, class-imbalance analysis | pandas · scikit-learn |
| [Data Merging and Cleaning](https://github.com/DakshrajKurki/IDS-Assignment) | pandas joins and median imputation on the Pima diabetes data | pandas |

</details>

<details>
<summary><b>Deep Learning and Generative AI</b></summary>
<br/>

| Project | What it shows | Stack |
|---|---|---|
| [GAN Diversity Analyzer](https://github.com/DakshrajKurki/GAN-Diversity-Analyzer) | Detects mode collapse with perceptual hashing, similarity heatmaps and PCA | Streamlit · PyTorch |
| [Real-time Drivable Space Segmentation](https://github.com/DakshrajKurki/Drivable-Space-Segmentation---Hackathon-Manipal-) | UNet trained from scratch on nuScenes, team lead (Manipal hackathon) | PyTorch · OpenCV |
| [Generative AI Notebooks](https://github.com/DakshrajKurki/Generative-AI---Assignment) | VAEs, DCGAN, StyleGAN latent space, style transfer, SD bias study, GPT-2 fine-tuning | PyTorch · TF · HF |
| [Deep Learning Projects](https://github.com/DakshrajKurki/Deep-Learning-Projects) | Gradient descent from scratch, loss functions, SGD vs Adam | NumPy · Keras |
| [Agentic AI Answer Evaluator (proposal)](https://github.com/DakshrajKurki/Agentic-ai-idea-proposal-) | Tool-based and reflection agent design for exam-style marking | Gemini · Streamlit |

</details>

<details>
<summary><b>Programming Fundamentals</b></summary>
<br/>

| Project | What it shows | Stack |
|---|---|---|
| [Recursion Practice](https://github.com/DakshrajKurki/DSA---) | 12 classic recursion problems | Python |
| [Guitar Inventory System](https://github.com/DakshrajKurki/Giss-Java) | OOP console app to add, remove and search stock | Java |
| [Random Number Game](https://github.com/DakshrajKurki/Random-Number-Game) | Browser game served by a Java HTTP server | Java · JS |
| [Java OOP Assignments](https://github.com/DakshrajKurki/Java-Assignments) | Classes, constructors, encapsulation | Java |
| [Full Stack Web Basics](https://github.com/DakshrajKurki/FSD_Dakshraj) | HTML, CSS, forms, responsive layouts, JS | HTML · CSS · JS |
| [Python Fundamentals](https://github.com/DakshrajKurki/Pyhton-assignment) and [Tic-Tac-Toe](https://github.com/DakshrajKurki/Tic-Tac-Toe-) | Core Python exercises and a 2-player game | Python |

</details>

<br/>

## Hackathons and programs

| Event | Project | Role |
|---|---|---|
| Razorpay AI Buildathon 2026 | Freeze-Risk Guardian | Builder |
| Paytm Build for India AI Hackathon, Bengaluru | Saathi (autonomous AI teammate for small merchants) | Builder |
| Smart India Hackathon 2026 | TrustLens (SIH26228) | Team lead, Mac and Cheese; cleared university round |
| GATEWAYS 2026 | DuoMind | Team XYNOVA |
| Manipal Hackathon | Drivable Space Segmentation | Team lead, Code Busters |
| 1M1B Green Internship (AICTE x Salesforce) | Green Ledgers | Project lead, data and backend |

<br/>

## Tech stack

| Area | Tools |
|---|---|
| **Data and BI** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt" /> <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white" alt="Polars" /> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" /> <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" alt="Tableau" /> <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel" /> |
| **ML and GenAI** | <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" /> <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square" alt="XGBoost" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" /> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" /> <img src="https://img.shields.io/badge/Gemini_%2F_Groq_APIs-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="LLM APIs" /> |
| **Apps and deployment** | <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" /> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/MCP_servers-191919?style=flat-square" alt="MCP" /> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" /> <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> |

<br/>

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=DakshrajKurki&theme=tokyonight&hide_border=true" height="165" alt="GitHub streak" />
</p>

<br/>

## Contact

I am looking for a **Jan–Jun 2027 internship with a PPO**, and fresher roles from May 2027 in **Forward Deployed Engineering, Analytics Engineering, Data Analytics and GenAI**. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/dakshraj-singh-chandawat-0a6349314) or [email](mailto:dakshrajkurki@gmail.com).

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:1E90FF,100:0F172A&height=70&section=footer" alt="" />
</p>
