<h1 align="center">Hi, I'm Daksh Garg 👋</h1>

<p align="center">
  <b>Software Engineering · Applied AI · Robotics</b><br/>
  B.Tech CSE (Data Science) @ Amity University &nbsp;·&nbsp; BS Data Science @ IIT Madras
</p>

<p align="center">
  <a href="https://thedgarg31.github.io"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/daksh-garg-a81a54287/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:dgav3105@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://leetcode.com/u/thedgarg31/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/></a>
</p>

---

### 🧭 About me

I build systems that **see, decide and act** — from vision-guided robot arms to fault-tolerant LLM agent pipelines.

- 🤖 **Robotics & RL** — vision-guided grasping on a Kassow 7-DOF arm (ROS2, YOLO11, RealSense, SAC in MuJoCo); research manuscript in preparation
- 🧠 **AI / ML** — LangGraph agents, interpretable ML, evolutionary optimisation (NSGA-II), evaluation done properly (leakage-free splits, cross-prompt tests)
- ⚙️ **Software engineering** — FastAPI backends, webhooks, CI/CD, and test suites that actually catch bugs (21 → 164 tests at WINNIIO)
- 📈 **Systems & quant** — a C++20 order-book matching engine (16.4M ops/s, 111 ns p50, lock-free SPSC feed queue) and an RL market maker trained against it, benchmarked against Avellaneda–Stoikov

**How I work:** I ask *why* before I change anything, leave code better tested than I found it, and say clearly what I built versus what the team built.

**Beyond code:** chess, guitar, reading, the gym and trekking · English and Hindi (fluent); French, Sanskrit and Korean (elementary).

---

### 💼 Experience

**Research Intern — Robotics & AI** · *Eastern International University, Vietnam* · May – Jul 2026
> Vision-guided grasping pipeline for a Kassow 7-DOF arm: YOLO11s on Intel RealSense D435 frames → 2D-to-3D projection with a 5×5 depth ROI and deque smoothing → ROS2 Humble control nodes. Soft Actor-Critic experiments in MuJoCo (simulation). A research report is in preparation. → [`KASSOW`](https://github.com/thedgarg31/KASSOW) (team repository, my fork)

**Software Engineering Intern (Remote)** · *WINNIIO AB (LifeAtlas Platform)* · May – Jul 2026
> 7-node LangGraph recommendation pipeline behind FastAPI that always returns 3 cards, even when the LLM or Supabase fails. Grew pytest suite from 21 → 164 tests (63/63 integration), built an HMAC-SHA256 verified webhook; ranked **2nd of 32 interns**. My PRs: [#33](https://github.com/LifeAtlas/lpi-platform/pull/33), [#42](https://github.com/LifeAtlas/lpi-platform/pull/42), [#53](https://github.com/LifeAtlas/lpi-platform/pull/53) → [`lpi-platform`](https://github.com/LifeAtlas/lpi-platform) (team repository)

**Open Source Contributor** · *JWOC, GSSoC, community projects* · 2025 – 2026
> Merged PRs in [namel3ss](https://github.com/namel3ss-Ai/namel3ss/pull/24) (AI-native language), [CinderPeak](https://github.com/SharonIV0x86/CinderPeak/pull/35) (C++ graph library), [SIPNET](https://github.com/PecanProject/sipnet/pull/60) and more.

---

### 🚀 Featured projects

| | Project | What it is | Stack |
|:-:|---|---|---|
| 🦾 | **[KASSOW — Vision-Guided Robotic Grasping](https://github.com/thedgarg31/KASSOW)** | Perception → 3D localisation → grasp on a real 7-DOF arm; SAC & PPO policies trained in simulation (MuJoCo). Team repository, my fork | `ROS2` `YOLO11` `RealSense` `MuJoCo` `SB3` |
| 🧠 | **[LifeAtlas LPI — Agentic Recommendation Engine](https://github.com/LifeAtlas/lpi-platform)** | Fault-tolerant 7-node LangGraph pipeline with guaranteed fallback, HMAC webhooks, 164 tests. Team repository; I wrote the pipeline, tests and webhook | `FastAPI` `LangGraph` `Supabase` `pytest` |
| 🎙️ | **[ONE FOR ALL — Voice Agent + E-BRAIN memory](https://github.com/thedgarg31/one-for-all-web)** | Voice-first assistant that plans and runs tasks in your browser, with approval before risky actions. Its memory layer, **[E-BRAIN](https://github.com/thedgarg31/ebrain-SNH-AI-03-Hackhathon-2026-)**, keeps the quote behind every fact and records corrections instead of overwriting them (deterministic rule engine, MCP for Claude Code and Codex, row-level security). Team project, co-built with @jvsing | `Next.js 16` `LangGraph` `Pipecat` `FastAPI` `Supabase` `MCP` |
| 🔍 | **[EssayLens — Interpretable AI-Text Detection](https://github.com/thedgarg31/essaylens-ai-detector)** | 9 interpretable features + logistic regression; 84% test acc, 86.2% leave-one-prompt-out; 357 tests | `Python` `scikit-learn` `FastAPI` `React` |
| 🩺 | **[PaperDoc — Explainable Maternal-Health AI](https://github.com/thedgarg31/paperdoc)** | Distils a neural net into a printable fuzzy rulebook; NSGA-II Pareto frontier of rules vs. agreement Team of three; I built the fuzzy engine, frontend, API and PDF cards · [demo](https://paperdoc-mh.onrender.com) (free hosting; may need a minute to wake)  | `NumPy` `Fuzzy logic` `NSGA-II` `React` `Express` |
| 🤖 | **[lob-rl-market-maker — RL Market Maker on a C++ Order Book](https://github.com/thedgarg31/lob-rl-market-maker)** | Soft Actor-Critic market maker trained against my own matching engine (pybind11) in a simulated market with informed traders. On 50 held-out sessions: highest mean PnL (617 vs 520 ticks for Avellaneda–Stoikov) and smallest inventory, while Avellaneda–Stoikov kept the better Sharpe (4.13 vs 3.52). Order-flow model: 44.1% vs 36.6% (majority) on 3-class direction | `C++20` `pybind11` `PyTorch` `Stable-Baselines3` `Gymnasium` |
| 📈 | **[orderbook-engine — Low-Latency Matching Engine](https://github.com/thedgarg31/orderbook-engine)** | C++20 limit order book: price-time priority, O(1) cancel, zero hot-path allocation; 16.4M mixed ops/s and 111 ns p50 per limit order on a shared CI runner. Lock-free SPSC queue (acquire/release, ThreadSanitizer in CI); measured 11.4x false-sharing and 7.9x branch-misprediction slowdowns | `C++20` `std::atomic` `CMake` `GoogleTest` `Google Benchmark` |

<details>
<summary><b>More projects</b></summary>

<br/>

| Project | Description | Stack |
|---|---|---|
| [Coy Discover](https://github.com/thedgarg31/coy-discover-assignment) | Swipe-based discovery with double-blind mutual matching, full test suite | Next.js, TypeScript, Prisma, Playwright |
| [StoryScape](https://github.com/thedgarg31/starry-tales-adventure) | Interactive reading platform for kids — 25+ stories, narration, streaks · [live](https://starry-tales-adventure.vercel.app) | React, TypeScript, Vite, Tailwind |
| [Reel vs Non-Reel Traffic Classifier](https://github.com/thedgarg31/VideoTrafficClassifier) | Samsung EnnovateX 2025: real-time on-device classification of video vs non-video traffic | Python, ML, Kotlin (Android) |
| [LPI Life Agent](https://github.com/thedgarg31/lpi-life-agent) | Explainable agent applying SMILE methodology via MCP tools and a local LLM | Python, Ollama, MCP |
| [Legal AI Platform](https://github.com/thedgarg31/legal-affairs-platform-app) | Legal document upload, risk analysis and lawyer discovery | Node.js, Express, MongoDB, Python |
| [Pet Adoption System](https://github.com/thedgarg31/adopt-now-app) | Full-stack adoption platform with JWT auth and favourites | React, Express, PostgreSQL |
| [Sankalp Insurance Management](https://github.com/thedgarg31/SANKALP) | Insurance management system (DBMS course project) | Node.js, Express, SQL |
| [Flight Booking DB](https://github.com/thedgarg31/DBMSFILE) · [University DB](https://github.com/thedgarg31/DBMS-2) | Relational schema design + Streamlit front ends | SQL, SQLite, Streamlit |

</details>

---

### 🌍 Open source

| Project | Contribution |
|---|---|
| [namel3ss-Ai/namel3ss](https://github.com/namel3ss-Ai/namel3ss) | [#24](https://github.com/namel3ss-Ai/namel3ss/pull/24) deterministic empty states for lists & tables · [#40](https://github.com/namel3ss-Ai/namel3ss/pull/40) badge UI component in the DSL (parser, manifest, tests) |
| [LifeAtlas/lpi-platform](https://github.com/LifeAtlas/lpi-platform) | [#33](https://github.com/LifeAtlas/lpi-platform/pull/33) agent orchestration pipeline · [#42](https://github.com/LifeAtlas/lpi-platform/pull/42) E2E integration tests · [#53](https://github.com/LifeAtlas/lpi-platform/pull/53) ZeroClaw HMAC webhook |
| [SharonIV0x86/CinderPeak](https://github.com/SharonIV0x86/CinderPeak) | [#35](https://github.com/SharonIV0x86/CinderPeak/pull/35) CI pipeline & pre-commit hooks for a C++ graph library |
| [OFA-Labs/one-for-all-web](https://github.com/OFA-Labs/one-for-all-web) | [#9](https://github.com/OFA-Labs/one-for-all-web/pull/9) Caps Lock agent extension, 3× faster voice orb |
| [PecanProject/sipnet](https://github.com/PecanProject/sipnet) | [#60](https://github.com/PecanProject/sipnet/pull/60) contribution guidelines for an ecosystem model in C |
| GSSoC '25 | Merged features in Codify, Flavor-ai, Housify, VIDEO_MEET, fash-ai-agent, skillup-tracker and more |

---

### 🛠️ Tech stack

**Languages** &nbsp; ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)

**AI / ML** &nbsp; ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-00FFFF?logo=yolo&logoColor=black) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)

**Robotics** &nbsp; ![ROS2](https://img.shields.io/badge/ROS2_Humble-22314E?logo=ros&logoColor=white) ![MuJoCo](https://img.shields.io/badge/MuJoCo-0B5FFF) ![RealSense](https://img.shields.io/badge/Intel_RealSense-0071C5?logo=intel&logoColor=white) ![RL](https://img.shields.io/badge/RL-SAC_·_PPO-6A1B9A)

**Backend** &nbsp; ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)

**Frontend** &nbsp; ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)

**Data & DevOps** &nbsp; ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

---

### 🏆 Achievements

- 🎓 **Amazon ML Summer School 2025** — selected participant
- 🥈 **Ranked 2nd of 32 interns** at WINNIIO AB (rated 9.5/10)
- 🌏 **International research internship** — Eastern International University, Vietnam
- 🇰🇷 **KOSME Korean Business Culture Programme** — selected among the top 51 of 200 participants for certification
- 🧑‍💻 Hackathons: Samsung EnnovateX, Gradium × TensorTonic Voice Challenge, CyberCup, PSB Hackathon
- 📜 Hands-on AI for Real-World Applications (IIT Kharagpur) · Generative AI Agents (IIT Bombay) · Python for Data Science (NPTEL, IIT Madras) · DSA in C++ (Coding Ninjas) — [all certifications](https://thedgarg31.github.io/certifications/)

---

### 📊 GitHub activity

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=thedgarg31&theme=tokyonight"/>
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=thedgarg31&theme=tokyonight"/>
</p>

<p align="center">
  <a href="https://leetcode.com/u/thedgarg31/"><img src="https://leetcard.jacoblin.cool/thedgarg31?theme=dark&font=Nunito&ext=heatmap"/></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/thedgarg31/thedgarg31/output/github-contribution-grid-snake-dark.svg" alt="contribution snake"/>
</p>
