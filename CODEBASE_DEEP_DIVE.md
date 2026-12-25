# Sane-Jtreet: Architectural & Technical Deep Dive

> **Autonomous Multi-Agent Financial Research & Trading Execution Platform**  
> *A stateful, dialectical AI trading desk combining LangGraph multi-agent orchestration, vector-backed reflection memory, multi-source financial data ingestion, and a modern React dashboard.*

---

## Table of Contents

1. [Executive Summary & High-Level Mission](#1-executive-summary--high-level-mission)
2. [Complete Technology Stack](#2-complete-technology-stack)
3. [System Architecture & Workflow Topologies](#3-system-architecture--workflow-topologies)
4. [LangGraph Core & State Management](#4-langgraph-core--state-management)
5. [The Multi-Agent Ecosystem](#5-the-multi-agent-ecosystem)
   - [Phase 1: Information Gathering Analysts](#phase-1-information-gathering-analysts)
   - [Phase 2: The Investment Research Debate](#phase-2-the-investment-research-debate)
   - [Phase 3: Trading Strategy Formulation](#phase-3-trading-strategy-formulation)
   - [Phase 4: The Tripartite Risk Management Debate](#phase-4-the-tripartite-risk-management-debate)
   - [Phase 5: Post-Processing & Signal Extraction](#phase-5-post-processing--signal-extraction)
6. [Long-Term Memory & Continuous Reflection System](#6-long-term-memory--continuous-reflection-system)
7. [Dataflows, Tool Interfaces & Financial Ingestion](#7-dataflows-tool-interfaces--financial-ingestion)
8. [Frontend Architecture & UI Design System](#8-frontend-architecture--ui-design-system)
9. [Configuration, Persistence & Database Layer](#9-configuration-persistence--database-layer)
10. [DevOps, Containerization & Orchestration](#10-devops-containerization--orchestration)
11. [Current Implementation Status & Future Roadmap](#11-current-implementation-status--future-roadmap)

---

## 1. Executive Summary & High-Level Mission

**Sane-Jtreet** (a playful nod to quantitative trading giant *Jane Street*) is an autonomous financial research platform that models the end-to-end investment committee of an institutional trading firm. 

Rather than relying on a single prompt or monolithic LLM inference, Sane-Jtreet employs **adversarial multi-agent debate and separation of concerns**:
- **Specialized Data Gathering**: Four dedicated analysts independently investigate market technicals, social sentiment, macroeconomic news, and fundamental financial filings.
- **Dialectical Bull vs. Bear Debate**: Rather than synthesizing a bland consensus, dedicated Bull and Bear researchers challenge each other's assumptions across iterative debate rounds.
- **Hierarchical Governance**: A Research Manager adjudicates the debate, a Trader formulates an actionable execution plan, and a tripartite Risk Committee (Risky, Conservative, and Neutral debaters) stress-tests the proposal under a Risk Manager Judge.
- **Self-Improving Memory (Reflection)**: Utilizing vector databases (**ChromaDB**), the platform embeds market regimes and reflections from past profits and losses, injecting lessons learned into future debates so agents do not repeat historical mistakes.

---

## 2. Complete Technology Stack

| Layer | Technologies | Key Libraries & Tools |
| :--- | :--- | :--- |
| **Agent Orchestration** | Python 3.13+, LangGraph | `langgraph>=0.4.8`, `langchain-core` |
| **LLM Integrations** | OpenAI, Anthropic, Google Gemini | `langchain-openai>=0.3.23`, `langchain-anthropic>=0.3.15`, `langchain-google-genai>=2.1.5` |
| **Memory & Embeddings** | ChromaDB, OpenAI / Gemini Embeddings | `chromadb>=1.0.12`, `text-embedding-3-small`, `gemini-embedding-001`, `nomic-embed-text` |
| **Financial Data & Math** | Yahoo Finance, Finnhub, SimFin, Reddit, Google News, Stockstats | `yfinance>=0.2.63`, `finnhub-python>=2.4.23`, `stockstats>=0.6.5`, `praw>=7.8.1`, `pandas>=2.3.0`, `beautifulsoup4`, `tenacity` |
| **Backend API & Web** | FastAPI, Uvicorn, SQLAlchemy | `fastapi[all]>=0.116.2`, `sqlalchemy>=2.0.43`, `psycopg2-binary>=2.9.10`, `redis>=6.2.0` |
| **Frontend Framework** | React 19, TypeScript 5.8, Vite 7 | `react@19.1.1`, `react-dom@19.1.1`, `typescript@~5.8.3`, `vite@^7.1.6` |
| **UI & Styling** | Tailwind CSS v4, Lucide React, Radix UI | `@tailwindcss/postcss@^4.1.13`, `lucide-react@^0.544.0`, `@radix-ui/react-*`, `clsx`, `tailwind-merge` |
| **Data Visualization** | Recharts | `recharts@^3.2.1` |
| **Infrastructure & Ops** | Docker, Docker Compose, Nginx, uv | Multi-stage Dockerfiles, `uv` package installer, Nginx reverse proxy, GNU Makefile |

---

## 3. System Architecture & Workflow Topologies

The system operates as a distributed client-server application orchestrated via Docker Compose.

```mermaid
flowchart TB
    subgraph Client ["Frontend: React 19 + Vite (Port 5173 / 80)"]
        UI[Stock Dashboard UI]
        Hero[Hero & Stock Search]
        LP[Live Price & Ticker]
        KM[Key Financial Metrics]
        TA[Technical Analysis / Recharts]
        AC[Analyst Consensus]
        IT[Investment Thesis]
    end

    subgraph Gateway ["Nginx / Reverse Proxy"]
        Proxy["Reverse Proxy (nginx.conf)"]
    end

    subgraph Backend ["Backend: FastAPI (Port 8000)"]
        API["FastAPI App (app/__init__.py)"]
        Router["API Endpoints & Database Checks"]
        Engine["TradingAgentsGraph Engine"]
    end

    subgraph Orchestration ["LangGraph Multi-Agent Core"]
        State[AgentState / MessagesState]
        Analysts[Phase 1: 4 Data Gathering Analysts]
        InvestDebate[Phase 2: Bull vs Bear Debate]
        Trader[Phase 3: Execution Trader]
        RiskDebate[Phase 4: Tripartite Risk Committee]
        SignalProc[Phase 5: Signal Processor BUY/SELL/HOLD]
    end

    subgraph Storage ["Databases & Vector Memory"]
        PG[(PostgreSQL - Structured DB)]
        Chroma[(ChromaDB - Financial Situation Memory)]
        Redis[(Redis - Caching)]
        Disk[(Local Cache & State Logs / JSON)]
    end

    subgraph External ["External Data APIs & LLMs"]
        LLM["OpenAI / Anthropic / Google Gemini"]
        YFin["Yahoo Finance API"]
        Finn["Finnhub REST API"]
        Reddit["Reddit PRAW / JSONL"]
        GNews["Google News Scraper"]
        SimFin["SimFin Financials"]
    end

    UI --> Proxy
    Proxy -->|/api/*| API
    API --> Engine
    Engine --> State
    State --> Analysts
    Analysts <--> External
    Analysts --> InvestDebate
    InvestDebate <--> Chroma
    InvestDebate --> Trader
    Trader --> RiskDebate
    RiskDebate <--> Chroma
    RiskDebate --> SignalProc
    SignalProc --> Disk
    API --> PG
    Engine --> Redis
```

---

## 4. LangGraph Core & State Management

The core orchestration engine lives in `backend/app/graph/` and is built on LangGraph's `StateGraph`.

### 4.1 State Schemas (`backend/app/agents/utils/agent_states.py`)

Execution state is strongly typed using Python `TypedDict` and `Annotated` metadata:

#### 1. `InvestDebateState`
Tracks the iterative debate between the bullish and bearish researchers:
```python
class InvestDebateState(TypedDict):
    bull_history: Annotated[str, "Bullish Conversation history"]
    bear_history: Annotated[str, "Bearish Conversation history"]
    history: Annotated[str, "Conversation history"]
    current_response: Annotated[str, "Latest response"]
    judge_decision: Annotated[str, "Final judge decision"]
    count: Annotated[int, "Length of the current conversation"]
```

#### 2. `RiskDebateState`
Tracks the multi-perspective debate evaluating the proposed investment plan:
```python
class RiskDebateState(TypedDict):
    risky_history: Annotated[str, "Risky Agent's Conversation history"]
    safe_history: Annotated[str, "Safe Agent's Conversation history"]
    neutral_history: Annotated[str, "Neutral Agent's Conversation history"]
    history: Annotated[str, "Conversation history"]
    latest_speaker: Annotated[str, "Analyst that spoke last"]
    current_risky_response: Annotated[str, "Latest response by the risky analyst"]
    current_safe_response: Annotated[str, "Latest response by the safe analyst"]
    current_neutral_response: Annotated[str, "Latest response by the neutral analyst"]
    judge_decision: Annotated[str, "Judge's decision"]
    count: Annotated[int, "Length of the current conversation"]
```

#### 3. `AgentState` (Primary Graph State)
Inherits from LangGraph's `MessagesState`:
```python
class AgentState(MessagesState):
    company_of_interest: Annotated[str, "Company that we are interested in trading"]
    trade_date: Annotated[str, "What date we are trading at"]
    sender: Annotated[str, "Agent that sent this message"]
    market_report: Annotated[str, "Report from the Market Analyst"]
    sentiment_report: Annotated[str, "Report from the Social Media Analyst"]
    news_report: Annotated[str, "Report from the News Researcher of current world affairs"]
    fundamentals_report: Annotated[str, "Report from the Fundamentals Researcher"]
    investment_debate_state: Annotated[InvestDebateState, "Current state of the debate on if to invest or not"]
    investment_plan: Annotated[str, "Plan generated by the Analyst"]
    trader_investment_plan: Annotated[str, "Plan generated by the Trader"]
    risk_debate_state: Annotated[RiskDebateState, "Current state of the debate on evaluating risk"]
    final_trade_decision: Annotated[str, "Final decision made by the Risk Analysts"]
```

### 4.2 Graph Topology & Execution Flow (`setup.py`)

The graph is compiled dynamically by `GraphSetup.setup_graph()`:

```mermaid
flowchart TD
    START([START]) --> M_Analyst[Market Analyst]

    subgraph DataCollection [Phase 1: Sequential Analysts with Tool Loops]
        M_Analyst --> Cond_M{Tool calls?}
        Cond_M -- Yes --> Tools_M[tools_market] --> M_Analyst
        Cond_M -- No --> Clear_M[Msg Clear Market] --> S_Analyst[Social Analyst]

        S_Analyst --> Cond_S{Tool calls?}
        Cond_S -- Yes --> Tools_S[tools_social] --> S_Analyst
        Cond_S -- No --> Clear_S[Msg Clear Social] --> N_Analyst[News Analyst]

        N_Analyst --> Cond_N{Tool calls?}
        Cond_N -- Yes --> Tools_N[tools_news] --> N_Analyst
        Cond_N -- No --> Clear_N[Msg Clear News] --> F_Analyst[Fundamentals Analyst]

        F_Analyst --> Cond_F{Tool calls?}
        Cond_F -- Yes --> Tools_F[tools_fundamentals] --> F_Analyst
        Cond_F -- No --> Clear_F[Msg Clear Fundamentals]
    end

    Clear_F --> Bull[Bull Researcher]

    subgraph InvestmentDebate [Phase 2: Bull vs Bear Debate Loop]
        Bull --> Cond_Debate{Count >= 2 * max_rounds?}
        Cond_Debate -- Continue --> Bear[Bear Researcher]
        Bear --> Cond_Debate
        Cond_Debate -- Max rounds reached --> ResManager[Research Manager / Invest Judge]
    end

    ResManager --> Trader[Trader Agent]

    subgraph RiskDebate [Phase 4: Tripartite Risk Committee]
        Trader --> Risky[Risky Analyst]
        Risky --> Cond_Risk{Count >= 3 * max_rounds?}
        Cond_Risk -- Next --> Safe[Safe Analyst]
        Safe --> Cond_Risk
        Cond_Risk -- Next --> Neutral[Neutral Analyst]
        Neutral --> Cond_Risk
        Cond_Risk -- Max rounds reached --> RiskJudge[Risk Judge / Risk Manager]
    end

    RiskJudge --> END([END])
```

### 4.3 Routing & Conditional Logic (`conditional_logic.py`)

- **Analyst Tool Loops**: Evaluates `last_message.tool_calls`. If present, routes to `tools_{analyst}`; otherwise routes to `Msg Clear {analyst}`.
- **Investment Debate Rounds**:
  ```python
  def should_continue_debate(self, state: AgentState) -> str:
      if state["investment_debate_state"]["count"] >= 2 * self.max_debate_rounds:
          return "Research Manager"
      if state["investment_debate_state"]["current_response"].startswith("Bull"):
          return "Bear Researcher"
      return "Bull Researcher"
  ```
- **Risk Committee Round-Robin**:
  Cycles strictly between `Risky -> Safe -> Neutral -> Risky...` until `count >= 3 * max_risk_discuss_rounds`, whereupon it routes to `Risk Judge`.

---

## 5. The Multi-Agent Ecosystem

The backend instantiates two tiers of LLMs:
1. **Quick-Thinking LLM** (`gpt-4o-mini` by default): Used for data analysts, debaters, trader drafting, signal parsing, and reflections.
2. **Deep-Thinking LLM** (`o4-mini` or equivalent reasoning model): Used for the high-stakes arbitration roles (**Research Manager** and **Risk Manager**).

### Phase 1: Information Gathering Analysts

Each analyst receives tools bound to the LLM (`llm.bind_tools(tools)`), interacts with external APIs via `ToolNode`, and formats a structured report terminating in a Markdown summary table:

| Analyst | Module | Core Responsibilities & Focus | Data Sources Used |
| :--- | :--- | :--- | :--- |
| **Market Analyst** | `market_analyst.py` | Evaluates price action and up to 8 complementary technical indicators across 5 categories: Trend (50/200 SMA, 10 EMA), Momentum (RSI), Volatility (Bollinger Bands, ATR), Volume (VWMA), and MACD. | `yfinance`, `stockstats` |
| **Social Media Analyst** | `social_media_analyst.py` | Analyzes public sentiment, retail investor psychology, discussion volume, and community sentiment shifts. | Reddit (`r/stocks`, `r/wallstreetbets`), OpenAI web search |
| **News Analyst** | `news_analyst.py` | Tracks macroeconomic indicators, geopolitics, sector trends, and global breaking news over a 7-day lookback window. | Google News scraper, Finnhub News, Reddit Global News |
| **Fundamentals Analyst** | `fundamentals_analyst.py` | Analyzes 10-K/10-Q financial statements (Balance Sheet, Cash Flow, Income Statement), insider transactions, and Monthly Share Purchase Ratios (MSPR). | SimFin Financials, Finnhub Insider Sentiment & Transactions |

### Phase 2: The Investment Research Debate

- **Bull Researcher** (`bull_researcher.py`): Argues aggressively in favor of investment. Emphasizes competitive advantages, product moats, expansion metrics, revenue growth, and directly refutes bear claims with data.
- **Bear Researcher** (`bear_researcher.py`): Critiques the investment case. Focuses on margin compression, regulatory headwinds, debt structures, macroeconomic weakness, and counterpoints to bull claims.
- **Research Manager (Invest Judge)** (`research_manager.py`): Evaluates the debate dialectic. It is explicitly instructed:
  > *"Avoid defaulting to Hold simply because both sides have valid points; commit to a stance grounded in the debate's strongest arguments."*
  Outputs a clear verdict (`BUY`, `SELL`, or `HOLD`), the rationale, and a concrete `investment_plan` for the trader.

### Phase 3: Trading Strategy Formulation

- **Trader Agent** (`trader.py`): Receives the Research Manager's `investment_plan` alongside all 4 analyst reports. Synthesizes execution considerations (position sizing, risk-to-reward ratio, entry/exit levels) and formats a preliminary proposal concluding with:
  `FINAL TRANSACTION PROPOSAL: **BUY/HOLD/SELL**`.

### Phase 4: The Tripartite Risk Management Debate

The Trader's proposal is sent to a specialized Risk Committee:
1. **Risky Analyst** (`aggressive_debater.py`): Champions upside, bold capital allocation, and argues that excessive caution forfeits market-beating returns.
2. **Safe Analyst** (`conservative_debater.py`): Prioritizes capital preservation, volatility minimization, stress-testing against black swan events, and downside protection.
3. **Neutral Analyst** (`neutral_debater.py`): Acts as a voice of moderation, evaluating diversification, portfolio balance, and benchmark tracking.
4. **Risk Manager (Risk Judge)** (`risk_manager.py`): Adjudicates the three-way debate, refines the Trader's investment plan with concrete constraints, and issues the binding `final_trade_decision`.

### Phase 5: Post-Processing & Signal Extraction

- **Signal Processor** (`signal_processing.py`): Uses an LLM with a strict system constraint to extract exactly one token—`BUY`, `SELL`, or `HOLD`—from the verbose `final_trade_decision`.
- **State Logger** (`_log_state`): Serializes the entire execution trace, debate transcripts, individual analyst reports, and decisions to:
  `eval_results/{ticker}/TradingAgentsStrategy_logs/full_states_log_{trade_date}.json`.

---

## 6. Long-Term Memory & Continuous Reflection System

Implemented in `backend/app/agents/utils/memory.py` via `FinancialSituationMemory`, this system provides **reinforcement learning via agent reflection**:

```mermaid
sequenceDiagram
    autonumber
    actor Trader as Execution Engine
    participant Reflector as Reflector (reflection.py)
    participant LLM as Quick LLM (gpt-4o-mini)
    participant Chroma as ChromaDB Collection
    participant Agent as Bull/Bear/Trader/Judges

    Note over Trader,Chroma: Post-Trade Feedback Cycle
    Trader->>Reflector: reflect_and_remember(returns_losses)
    Reflector->>LLM: Prompt with Situation + Component Decision + P&L
    LLM-->>Reflector: Generate Reflection & Lessons Learned
    Reflector->>Chroma: add_situations([(situation_text, reflection_text)])
    Chroma-->>Chroma: Embed with text-embedding-3-small & index

    Note over Agent,Chroma: Future Analysis Cycle
    Agent->>Chroma: get_memories(curr_situation, n_matches=2)
    Chroma-->>Agent: Return top nearest reflections (1 - distance)
    Agent->>Agent: Inject past lessons directly into system prompt
```

### Memory Mechanics
1. **Situation Signature**: Formed by concatenating the Market, Sentiment, News, and Fundamentals reports:
   $$\text{curr\_situation} = \text{MarketReport} \parallel \text{SentimentReport} \parallel \text{NewsReport} \parallel \text{FundamentalsReport}$$
2. **Embedding Selection**: Automatically detects active backend:
   - OpenAI: `text-embedding-3-small`
   - Google: `gemini-embedding-001`
   - Ollama / Local: `nomic-embed-text`
3. **ChromaDB Collections**: Separate collections per agent role:
   - `bull_memory`, `bear_memory`, `trader_memory`, `invest_judge_memory`, `risk_manager_memory`
4. **Prompt Injection**: When analyzing a stock under similar technical/macro conditions, the top 2 historical reflections are dynamically injected into the agent's prompt to avoid repeating prior bad trades.

---

## 7. Dataflows, Tool Interfaces & Financial Ingestion

The `backend/app/dataflows/` directory houses all external integrations, exposed via `interface.py` through LangChain `@tool` definitions with typing annotations:

```
backend/app/dataflows/
├── interface.py              # Central LangChain tool definitions & wrappers
├── yfin_utils.py             # Yahoo Finance historical prices, dividends, balance sheets
├── stockstats_utils.py       # Technical indicator calculation engine (TA-Lib substitute)
├── google_news_utils.py      # Resilient Google News scraper with exponential backoff
├── reddit_utils.py           # Reddit sentiment parser with ticker regex mapping
├── finnhub_utils.py          # Finnhub JSON reader (insider sentiment & transactions)
└── utils.py                  # Date arithmetic, weekday conversion, class method decorators
```

### 7.1 Yahoo Finance (`yfin_utils.py`)
- Employs a class-level decorator `@decorate_all_methods(init_ticker)` that automatically instantiates and injects a `yf.Ticker(symbol)` instance into all method invocations.
- Ingests OHLCV historical bars, company profiles, analyst consensus recommendations, and cash flow/balance sheet statements.

### 7.2 Stockstats Indicator Engine (`stockstats_utils.py`)
- Wraps raw pandas DataFrames into `stockstats.StockDataFrame`.
- Supports both **offline mode** (reading pre-cached CSVs from `data_dir`) and **online mode** (fetching live 15-year history via `yf.download` and caching to `data_cache_dir`).
- Computes:
  - Moving Averages: `close_50_sma`, `close_200_sma`, `close_10_ema`
  - Momentum: `rsi`, `mfi`
  - Volatility: `boll`, `boll_ub`, `boll_lb`, `atr`
  - Volume: `vwma`
  - Trend: `macd`, `macds`, `macdh`

### 7.3 Google News Scraper (`google_news_utils.py`)
- Constructs date-windowed search queries (`https://www.google.com/search?q={query}&tbs=cdr:1,cd_min:{start},cd_max:{end}&tbm=nws`).
- Uses `BeautifulSoup` to parse headline containers (`div.MBeuO`), snippets (`.GI74Re`), publishing sources (`.NUnG9d span`), and timestamps.
- **Resilience Engine**: Implements `tenacity` retry with exponential backoff (`min=4s`, `max=60s`, up to 5 attempts) triggered on HTTP 429 rate limits, with jittered sleep (`2s-6s`) between requests.

### 7.4 Reddit Sentiment Aggregator (`reddit_utils.py`)
- Parses line-delimited JSON (`.jsonl`) streams and live Reddit APIs across subreddits like `r/wallstreetbets` and `r/stocks`.
- Uses regex alias dictionaries (e.g., matching `"AAPL"` to `"Apple"`, `"TSM"` to `"TSMC"` or `"Taiwan Semiconductor"`) against titles and `selftext`.
- Sorts and ranks by net upvotes (`ups`).

---

## 8. Frontend Architecture & UI Design System

The frontend is a modern React 19 SPA built with Vite and Tailwind CSS v4 in `frontend/`.

```
frontend/src/
├── App.tsx                     # Root application container & stock state
├── main.tsx                    # React DOM root entrypoint
├── index.css                   # Tailwind v4 directives & glassmorphic styling
└── components/
    ├── Hero.tsx                # Hero banner & interactive stock search
    ├── StockDashboard.tsx      # Main analytical layout container
    ├── sections/
    │   ├── LivePrice.tsx       # Real-time price banner & 4-card metric display
    │   ├── KeyMetrics.tsx      # 4-pillar financial grid (Valuation, Growth, Tech, Target)
    │   ├── TechnicalAnalysis.tsx # Recharts interactive price chart & indicator grid
    │   ├── AnalystConsensus.tsx# Multi-tier rating distribution & price targets
    │   └── InvestmentThesis.tsx# Bull vs Bear arguments & strategic timeline
    └── ui/
        ├── badge.tsx           # Radix-compatible badge primitive
        ├── button.tsx          # Interactive button primitive
        └── card.tsx            # Glassmorphic card container
```

### 8.1 Visual & UX Design System
- **Color Palette**: Deep dark background (`#0f0f0f`, `#0a0a0b`, `#111113`), vivid violet/purple accents (`#8a2be2`, `#9333ea`), emerald green positive states (`#22c55e`), rose red negative states (`#ef4444`).
- **Glassmorphism**: Cards feature `background: rgba(42, 42, 42, 0.6)` with `backdrop-filter: blur(10px)` and subtle glowing borders (`1px solid rgba(138, 43, 226, 0.3)`).
- **Animations**: CSS keyframes for `slideUp` (`0.8s ease-out`), card hover lifts (`translateY(-8px) scale(1.02)`), and glowing live status indicators.

### 8.2 Component Hierarchy & Data Flow

```mermaid
graph TD
    App["App.tsx (selectedStock: 'AAPL')"]
    App --> Hero["Hero.tsx (StockSearch Input)"]
    App --> Dashboard["StockDashboard.tsx (props: stock)"]
    
    Dashboard --> LP["LivePrice.tsx"]
    Dashboard --> KM["KeyMetrics.tsx"]
    Dashboard --> TA["TechnicalAnalysis.tsx"]
    Dashboard --> AC["AnalystConsensus.tsx"]
    Dashboard --> IT["InvestmentThesis.tsx"]

    LP --> PC["PriceCard (Price, Market Cap, Volume, 52W Range)"]
    KM --> MC["MetricCard (Valuation, Growth, Technical, Target)"]
    TA --> RC["Recharts AreaChart + Indicator Badges (RSI, MACD, SMA)"]
```

---

## 9. Configuration, Persistence & Database Layer

### 9.1 Global Configuration (`backend/app/core/default_config.py` & `config.py`)

Configuration is managed via a centralized singleton dictionary:
```python
DEFAULT_CONFIG = {
    "project_dir": ...,
    "results_dir": os.getenv("TRADINGAGENTS_RESULTS_DIR", "./results"),
    "data_dir": "/path/to/data",
    "data_cache_dir": ".../dataflows/data_cache",
    "llm_provider": "openai",         # 'openai', 'anthropic', 'google', 'ollama'
    "deep_think_llm": "o4-mini",
    "quick_think_llm": "gpt-4o-mini",
    "backend_url": "https://api.openai.com/v1",
    "max_debate_rounds": 1,
    "max_risk_discuss_rounds": 1,
    "max_recur_limit": 100,
    "online_tools": True,
}
```

### 9.2 Relational Database & ORM (`backend/app/core/database.py`)
- Configured with SQLAlchemy 2.0 connected to PostgreSQL via `DATABASE_URL`.
- Provides connection pooling and FastAPI dependency injection (`get_db()`):
  ```python
  def get_db():
      db = SessionLocal()
      try:
          yield db
      finally:
          db.close()
  ```
- Built-in verification endpoint: `GET /api/db-version` executes `SELECT version()` to validate database connectivity.

---

## 10. DevOps, Containerization & Orchestration

The project provides complete development and production environments managed through Docker Compose and a comprehensive `Makefile`.

### 10.1 Multi-Stage Dockerfiles

#### Backend (`backend/Dockerfile`)
- Uses `python:3.13-slim`.
- Uses Astral's `uv` binary (`COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/`) for fast, reproducible dependency resolution (`uv sync --frozen`).
- **Dev stage**: Runs `uvicorn app:app --reload` with host volume mounts.
- **Prod stage**: Runs `uvicorn app:app --workers 4` with compiled dependencies.

#### Frontend (`frontend/Dockerfile`)
- Uses `node:alpine`.
- **Dev stage**: Runs `npm run dev` with hot-module reloading.
- **Build stage**: Executes `tsc -b && vite build` into `/frontend/dist`.
- **Prod stage**: Uses lightweight `nginx:alpine` to serve `/dist` and reverse-proxy API requests (`nginx.conf`).

### 10.2 Service Composition

| Service | Development (`docker-compose.dev.yml`) | Production (`docker-compose.prod.yml`) |
| :--- | :--- | :--- |
| **`db`** | `postgres:alpine` with healthcheck | `postgres:alpine` with healthcheck |
| **`backend`** | Port `8000:8000`, local folder mounted, reload enabled | Port `8000:8000`, 4 Uvicorn workers |
| **`frontend`** | Port `5173:5173`, local folder mounted, Vite dev server | Port `80:80`, Nginx static server + proxy |

### 10.3 Makefile Automation Suite

The repository includes a battle-tested `Makefile` providing 20+ commands:
- `make dev` / `make up`: Start full development stack with hot-reloading.
- `make prod`: Start production containerized stack.
- `make build` / `make prod-build`: Rebuild Docker images.
- `make down` / `make stop` / `make prune`: Teardown and Docker system cleanup.
- `make shell-backend`: Open bash in backend container.
- `make shell-db`: Open `psql` shell connected to PostgreSQL.
- `make logs` / `make logs-backend` / `make logs-frontend`: Stream service logs.

---

## 11. Current Implementation Status & Future Roadmap

### Summary of Completed Architecture
- Full LangGraph multi-agent graph with 8 distinct agent personas and 2 arbitrator judges.
- Dual debate cycles: Bull/Bear research debate and 3-way Risk Management debate.
- Full reflection and ChromaDB long-term memory system.
- Multi-provider LLM support (OpenAI, Anthropic Claude, Google Gemini, Ollama).
- Multi-source data ingestion pipeline (Yahoo Finance, Stockstats, Finnhub, Google News, Reddit, SimFin).
- Production-grade containerization with Nginx, PostgreSQL, and `uv`.
- Dark-mode React 19 financial dashboard with Recharts visualizations.

### Recommended Next Steps for Evolution
1. **API Integration Wire-Up**:
   - Currently, `frontend/src/components/sections/` display high-fidelity UI templates and loading skeletons.
   - *Recommendation*: Expose a FastAPI route `POST /api/analyze` that triggers `TradingAgentsGraph.propagate(ticker, date)` and streams agent tokens/reports via Server-Sent Events (SSE) or WebSockets to display live agent debates on the frontend.
2. **Database Persistence Models**:
   - `backend/app/models/` and `backend/app/schemas/` are currently clean stubs.
   - *Recommendation*: Implement SQLAlchemy models for `StockAnalysisRun`, `AgentReport`, `DebateTranscript`, and `TradeSignal` to persist historical runs directly into PostgreSQL.
3. **Async Background Task Queue**:
   - Since running full multi-round agent debates with tool calls takes 15–45 seconds, integrating Celery or Redis Streams (`ARQ`) will allow asynchronous background analysis jobs with frontend status polling.

---

*Document compiled from full-codebase static and AST inspection.*
