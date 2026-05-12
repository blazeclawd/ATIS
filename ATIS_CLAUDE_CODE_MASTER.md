# ATIS — AI Trading Intelligence System
## Complete Claude Code Build Brief

> **READ THIS ENTIRE FILE BEFORE WRITING A SINGLE LINE OF CODE.**
> This is the authoritative specification. When in doubt, refer back here.

---

## SECTION 0 — Claude Code Usage Instructions (Read First)

### Terminal vs App — Use TERMINAL (CLI)

**Always run Claude Code in the terminal, not the web/desktop app.**
Reasons:
- Terminal gives you direct filesystem access — Claude reads, writes, and runs your actual project files
- No copy-paste friction between Claude's output and your codebase
- You can run `python`, `pip`, `pytest`, `redis-cli` in the same session
- Claude Code in terminal can execute commands and see real output
- The app is for chat; the terminal is for building

### How to Start Each Session

```bash
# Install Claude Code if not done
npm install -g @anthropic-ai/claude-code

# Navigate to project root FIRST, then launch
cd ~/atis
claude

# Inside Claude Code, always start with:
/model sonnet   # default — use this for 90% of work
```

### Model Strategy (Saves Tokens — Important for Budget)

| Task | Model | Command |
|---|---|---|
| Writing new agents, logic, config | Sonnet (default) | `/model sonnet` |
| Debugging a hard problem | Opus | `/model opus` |
| Renaming files, small edits, boilerplate | Haiku | `/model haiku` |
| Planning before big changes | Opus then switch | `/model opusplan` |

**Rule:** Never leave Opus on by default. Switch back to Sonnet after planning.

### Token-Saving Habits

- Run `/clear` between unrelated tasks (switching from agent code to config)
- Run `/compact` when context gets long (keeps summary, clears history)
- Reference files by path — don't paste file contents: say `look at src/agents/data_agent.py`
- Use `.claudeignore` to hide irrelevant folders (see below)
- Use plan mode before touching more than 3 files: "Before changing anything, list every file you'll touch and what you'll change in each"
- Run `/cost` to see current session spend

### .claudeignore (create this in project root)

```
__pycache__/
*.pyc
.git/
.venv/
node_modules/
*.log
data/raw/
*.csv
*.parquet
.env
```

---

## SECTION 1 — Project Overview

**Project Name:** ATIS — AI Trading Intelligence System
**Purpose:** Monitor crypto and forex markets 24/7, detect high-probability trading setups using technical analysis + news sentiment, and send formatted alerts to Telegram. **Never execute trades. Never connect to a brokerage with write permissions.**

**Core constraint:** This system OBSERVES and ALERTS only. Zero trade execution. Zero order placement. Read-only market data access at all times.

**AI Stack:**
- **Build tool:** Claude Code (terminal)
- **Runtime AI:** Google Gemini API (free tier)
  - Gemini 2.5 Flash → signal synthesis (main reasoning agent)
  - Gemini 2.5 Flash-Lite → news classification (fast, high volume)
- **No Anthropic API calls at runtime** — only Gemini

**Why Gemini at runtime:** Free tier covers all signal volume (250 req/day Flash, 1000 req/day Flash-Lite). Paid tier costs ~$0.30/M tokens if ever exceeded. $300 Google Cloud credit as buffer.

---

## SECTION 2 — Architecture Overview

### The 5-Agent System

```
┌─────────────────────────────────────────────────────────┐
│                    EVENT BUS (Redis)                     │
└─────────────────────────────────────────────────────────┘
        │                │               │
        ▼                ▼               ▼
┌──────────────┐  ┌────────────┐  ┌───────────────┐
│  DATA INTEL  │  │    NEWS    │  │  ORCHESTRATOR │
│    AGENT     │  │  AGENT     │  │    AGENT      │
│ (No LLM)     │  │ (Haiku FL) │  │  (Flash)      │
└──────────────┘  └────────────┘  └───────────────┘
        │                │               │
        └────────────────┴───────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │  SIGNAL SYNTH    │
              │    AGENT         │
              │  (Flash)         │
              └──────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │  ALERT & TRACK   │
              │    AGENT         │
              │  (No LLM)        │
              └──────────────────┘
```

### Pipeline Flow (Critical — Never Skip Steps)

```
1. WebSocket OHLCV stream (Binance/OANDA) → Redis cache
2. On candle close → compute ALL indicators (TA-Lib, pure Python)
3. Check: 3+ indicators aligned? MTF confirmed? RR > 2.0? Regime OK?
4. If YES → emit CandidateSignal event  ← LLM GATE STARTS HERE
5. Attach cached sentiment score + regime label
6. Call Gemini Flash for signal synthesis + narrative
7. If confidence ≥ 75 → dispatch alert to Telegram
8. Log everything to SQLite regardless of confidence
```

**RULE: LLM is NEVER called before step 4. Steps 1–3 are pure Python.**
This keeps runtime costs near zero and prevents alert noise.

---

## SECTION 3 — Project File Structure

Create exactly this structure. Do not deviate.

```
atis/
├── CLAUDE.md                    ← Claude Code reads this every session
├── .claudeignore
├── .env.example
├── .env                         ← never commit this
├── requirements.txt
├── docker-compose.yml
├── README.md
│
├── config/
│   ├── __init__.py
│   ├── settings.py              ← all configuration, loaded from .env
│   ├── assets.py                ← list of monitored assets
│   └── indicators.py            ← indicator parameters
│
├── src/
│   ├── __init__.py
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── base_agent.py        ← abstract base class all agents inherit
│   │   ├── data_agent.py        ← Agent 1: OHLCV + indicators (no LLM)
│   │   ├── news_agent.py        ← Agent 2: news polling + Gemini classification
│   │   ├── orchestrator.py      ← Agent 3: signal gate + coordination
│   │   ├── synthesis_agent.py   ← Agent 4: Gemini signal narrative
│   │   └── alert_agent.py       ← Agent 5: Telegram + DB logging
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── event_bus.py         ← Redis pub/sub wrapper
│   │   ├── state_store.py       ← Redis get/set/TTL helper
│   │   ├── signal_gate.py       ← deterministic pre-LLM filters
│   │   ├── confidence.py        ← weighted confidence formula
│   │   └── regime.py            ← market regime classifier
│   │
│   ├── indicators/
│   │   ├── __init__.py
│   │   ├── momentum.py          ← RSI, MACD, CCI
│   │   ├── trend.py             ← EMA stack, market structure
│   │   ├── volatility.py        ← ATR, Bollinger Bands
│   │   └── volume.py            ← volume spikes, liquidity sweeps
│   │
│   ├── data/
│   │   ├── __init__.py
│   │   ├── exchange_client.py   ← ccxt WebSocket wrapper
│   │   ├── ohlcv_cache.py       ← Redis OHLCV read/write
│   │   └── news_client.py       ← CryptoPanic + NewsAPI clients
│   │
│   ├── gemini/
│   │   ├── __init__.py
│   │   ├── client.py            ← Gemini API wrapper with retry/backoff
│   │   ├── prompts.py           ← all prompt templates (no prompts in agents)
│   │   └── rate_limiter.py      ← respects free tier limits
│   │
│   └── utils/
│       ├── __init__.py
│       ├── logger.py            ← Loguru setup
│       ├── formatters.py        ← Telegram message formatter
│       └── validators.py        ← signal data validation
│
├── db/
│   ├── __init__.py
│   ├── database.py              ← SQLite connection + migrations
│   └── models.py                ← signal log, news log, alert log schemas
│
├── tests/
│   ├── __init__.py
│   ├── test_indicators.py
│   ├── test_signal_gate.py
│   ├── test_confidence.py
│   └── fixtures/
│       └── sample_ohlcv.json    ← static test data, never live data in tests
│
└── scripts/
    ├── run_system.py            ← main entry point, starts all agents
    ├── test_signal.py           ← fire a fake signal to test full pipeline
    └── backfill_history.py      ← fetch historical OHLCV for testing
```

---

## SECTION 4 — CLAUDE.md (Project Memory File)

**This file lives at `atis/CLAUDE.md`. Claude Code reads it automatically on every session.**
Create it exactly as written below.

```markdown
# ATIS Project — Claude Code Context

## What This Is
AI Trading Intelligence System. Monitors markets, generates alerts. NEVER executes trades.

## Tech Stack
- Python 3.11+
- Redis 7 (hot state, event bus)
- SQLite (signal log)
- ccxt / ccxt.pro (exchange WebSocket)
- TA-Lib + pandas-ta (indicators)
- google-generativeai SDK (Gemini Flash, Flash-Lite)
- python-telegram-bot (alerts)
- APScheduler (news polling)
- Loguru (logging)
- pytest (tests)

## Agent Responsibilities (DO NOT blur these boundaries)
- data_agent.py: OHLCV ingest + ALL indicator calculation. NO LLM calls ever.
- news_agent.py: polls news APIs, calls Gemini Flash-Lite for classification only
- orchestrator.py: receives CandidateSignal, runs gate checks, coordinates synthesis
- synthesis_agent.py: calls Gemini Flash to write signal narrative + confidence score
- alert_agent.py: Telegram dispatch + SQLite logging. NO LLM calls.

## Critical Rules
1. LLM calls ONLY in news_agent.py (Flash-Lite) and synthesis_agent.py (Flash)
2. All price level calculations (SL, TP, RR) are DETERMINISTIC — never let Gemini calculate them
3. Entry = current_close, SL = entry - (1.5 * ATR_14), TP = entry + (SL_distance * target_RR)
4. Signal fires only when: indicators_aligned >= 3 AND rr >= 2.0 AND mtf_aligned AND regime != 'shock'
5. Cooldown: same asset + same direction cannot alert within 4 hours
6. Confidence gate: < 60 discard, 60-74 log only, 75-84 send WATCH alert, 85+ send HIGH alert

## Redis Key Schema
- ohlcv:{asset}:{timeframe} → List of last 500 candles (JSON)
- indicators:{asset}:{timeframe} → Hash of latest indicator values
- sentiment:{asset} → Hash {score, direction, intensity, updated_at} TTL=3600
- regime:{asset} → String ('trending'|'ranging'|'shock') TTL=1800
- cooldown:{asset}:{direction} → String '1' TTL=14400 (4 hours)
- signal_dedup:{hash} → String '1' TTL=86400

## Timeframes
5m, 15m, 1h, 4h, 1D
MTF rule: a signal on 5m/15m is ONLY valid if 1h AND 4h agree on direction

## Assets (Phase 1)
Crypto: BTCUSDT, ETHUSDT, SOLUSDT
Forex: EURUSD, GBPUSD

## Confidence Formula (implemented in src/core/confidence.py)
score = (
  mtf_alignment_score   * 0.25 +   # 0-100, weighted by TF size
  indicator_confluence  * 0.25 +   # 0-100, based on count + type weights
  rr_quality_score      * 0.20 +   # 0-100, RR 2:1=50, 3:1=75, 4:1=90, 5:1=100
  sentiment_alignment   * 0.15 +   # 0-100, direction match vs news
  market_structure      * 0.10 +   # 0-100, BOS/CHOCH/sweep confirmation
  regime_bonus          * 0.05     # 0-100, regime matches signal type
)
Hard overrides to 0: regime=='shock', rr<2.0, mtf_score<40

## Gemini Free Tier Limits (respect these)
- Flash: 10 RPM, 250 RPD → used for synthesis only (~5-10 calls/day)
- Flash-Lite: 15 RPM, 1000 RPD → used for news classification (~100-200 calls/day)
- Rate limiter in src/gemini/rate_limiter.py enforces these

## Environment Variables (see .env.example)
GEMINI_API_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID,
BINANCE_API_KEY (read-only), OANDA_API_KEY,
CRYPTOPANIC_API_KEY, NEWS_API_KEY, REDIS_URL, DB_PATH

## Testing Rules
- Never use live market data in tests — use fixtures/sample_ohlcv.json
- Every indicator function must have a unit test
- Every gate check must have a test for pass AND fail case
- Run: pytest tests/ -v before every commit

## Code Style
- Type hints on all function signatures
- Docstrings on all public methods
- Dataclasses for all data structures (Signal, CandidateSignal, SentimentScore, etc.)
- All magic numbers in config/settings.py or config/indicators.py — never hardcoded
- Async/await throughout (asyncio-based event loop)
- Loguru for all logging — never print()
```

---

## SECTION 5 — Environment & Dependencies

### .env.example

```env
# Gemini (Google AI Studio — free tier)
GEMINI_API_KEY=your_key_here

# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# Exchange APIs (READ-ONLY keys only — never trading permissions)
BINANCE_API_KEY=your_key
BINANCE_API_SECRET=your_secret
OANDA_API_KEY=your_key
OANDA_ACCOUNT_ID=your_account

# News APIs
CRYPTOPANIC_API_KEY=your_key   # free at cryptopanic.com
NEWS_API_KEY=your_key           # free at newsapi.org

# Infrastructure
REDIS_URL=redis://localhost:6379/0
DB_PATH=./db/atis.db

# System Config
LOG_LEVEL=INFO
CONFIDENCE_ALERT_THRESHOLD=75
CONFIDENCE_LOG_THRESHOLD=60
COOLDOWN_HOURS=4
MAX_SIGNALS_PER_DAY=20         # safety cap
DRY_RUN=true                   # set false only when ready for live alerts
```

### requirements.txt

```
# Exchange & Market Data
ccxt>=4.3.0
ccxt[async]

# Technical Analysis
TA-Lib>=0.4.28
pandas-ta>=0.3.14b
pandas>=2.2.0
numpy>=1.26.0

# Google Gemini
google-generativeai>=0.7.0

# Redis
redis>=5.0.0
hiredis>=2.3.0

# Database
aiosqlite>=0.20.0

# Telegram
python-telegram-bot>=21.0

# Scheduling
APScheduler>=3.10.0

# HTTP
aiohttp>=3.9.0
httpx>=0.27.0

# Logging
loguru>=0.7.0

# Environment
python-dotenv>=1.0.0

# Utilities
dataclasses-json>=0.6.0
pydantic>=2.6.0

# Testing
pytest>=8.0.0
pytest-asyncio>=0.23.0

# Dev tools
black>=24.0.0
ruff>=0.3.0
```

---

## SECTION 6 — Core Data Structures

**Build these FIRST before any agent code. Everything else depends on them.**

```python
# src/core/models.py — Claude Code: implement these exactly

from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional
from enum import Enum

class Direction(Enum):
    LONG = "LONG"
    SHORT = "SHORT"

class Regime(Enum):
    TRENDING = "trending"
    RANGING = "ranging"
    SHOCK = "shock"

class AlertTier(Enum):
    HIGH = "HIGH"        # confidence >= 85
    WATCH = "WATCH"      # confidence 75-84
    LOG_ONLY = "LOG"     # confidence 60-74
    DISCARD = "DISCARD"  # confidence < 60

@dataclass
class Candle:
    timestamp: datetime
    open: float
    high: float
    low: float
    close: float
    volume: float
    asset: str
    timeframe: str

@dataclass
class IndicatorSnapshot:
    asset: str
    timeframe: str
    timestamp: datetime
    rsi_14: Optional[float] = None
    macd_line: Optional[float] = None
    macd_signal: Optional[float] = None
    macd_hist: Optional[float] = None
    cci_20: Optional[float] = None
    ema_9: Optional[float] = None
    ema_21: Optional[float] = None
    ema_50: Optional[float] = None
    ema_200: Optional[float] = None
    atr_14: Optional[float] = None
    bb_upper: Optional[float] = None
    bb_middle: Optional[float] = None
    bb_lower: Optional[float] = None
    volume_sma_20: Optional[float] = None
    volume_ratio: Optional[float] = None  # current / sma_20
    bos_detected: bool = False            # break of structure
    choch_detected: bool = False          # change of character
    liquidity_sweep: bool = False

@dataclass
class SentimentScore:
    asset: str
    score: float           # -100 to +100 (negative=bearish, positive=bullish)
    direction: str         # "bullish" | "bearish" | "neutral"
    intensity: float       # 0-100
    high_impact_active: bool = False   # FOMC, CPI, ETF news active
    updated_at: datetime = field(default_factory=datetime.utcnow)
    article_count: int = 0

@dataclass
class MTFAlignment:
    asset: str
    direction: Direction
    aligned_timeframes: list[str]   # e.g. ["1h", "4h", "1D"]
    score: float                    # 0-100 weighted score
    is_valid: bool                  # True if 1h AND 4h agree minimum

@dataclass
class CandidateSignal:
    """Emitted by data_agent when deterministic gates pass. Pre-LLM."""
    asset: str
    direction: Direction
    entry_price: float
    stop_loss: float
    take_profit: float
    risk_reward: float
    atr_14: float
    indicators_fired: list[str]     # e.g. ["RSI_oversold", "MACD_bullish", "EMA_cross"]
    indicator_count: int
    timeframe: str                  # trigger timeframe
    mtf: MTFAlignment
    regime: Regime
    sentiment: SentimentScore
    timestamp: datetime = field(default_factory=datetime.utcnow)
    signal_id: str = ""             # set by orchestrator

@dataclass
class ConfidenceBreakdown:
    """Computed by src/core/confidence.py — fully deterministic, no LLM"""
    mtf_score: float
    indicator_score: float
    rr_score: float
    sentiment_score: float
    structure_score: float
    regime_bonus: float
    total: float
    tier: AlertTier
    disqualified: bool
    disqualify_reason: Optional[str] = None

@dataclass
class ApprovedSignal:
    """Output of synthesis_agent — ready for delivery"""
    candidate: CandidateSignal
    confidence: ConfidenceBreakdown
    narrative: str          # Gemini-written human-readable explanation
    summary_line: str       # one-line version for compact alerts
    warnings: list[str]     # contradicting signals, caveats
    tier: AlertTier
    timestamp: datetime = field(default_factory=datetime.utcnow)
```

---

## SECTION 7 — Confidence Scoring (Implement Exactly)

```python
# src/core/confidence.py
# This is the most important file in the system.
# Claude Code: implement this function exactly as specified.
# DO NOT let Gemini calculate confidence. This is always deterministic.

def calculate_confidence(signal: CandidateSignal) -> ConfidenceBreakdown:

    # ── MTF SCORE (25%) ────────────────────────────────────────────────
    # Weight: 1D=10, 4h=8, 1h=5, 15m=3, 5m=2 → max=28 → normalize to 100
    TF_WEIGHTS = {"1D": 10, "4h": 8, "1h": 5, "15m": 3, "5m": 2}
    raw_mtf = sum(TF_WEIGHTS.get(tf, 0) for tf in signal.mtf.aligned_timeframes)
    mtf_score = min(100.0, (raw_mtf / 28) * 100)

    # ── INDICATOR CONFLUENCE SCORE (25%) ───────────────────────────────
    # Weights by type: trend=1.5, momentum=1.0, volatility=1.2, volume=1.3
    INDICATOR_WEIGHTS = {
        "EMA_cross": 1.5, "EMA_stack": 1.5, "trendline_break": 1.5,
        "BOS": 1.5, "CHOCH": 1.5,
        "RSI_oversold": 1.0, "RSI_overbought": 1.0,
        "MACD_bullish": 1.0, "MACD_bearish": 1.0,
        "CCI_reversal": 1.0,
        "ATR_expansion": 1.2, "BB_squeeze_break": 1.2,
        "volume_spike": 1.3, "liquidity_sweep": 1.3,
    }
    raw_conf = sum(INDICATOR_WEIGHTS.get(i, 1.0) for i in signal.indicators_fired)
    max_possible = 9 * 1.5  # approx max weighted indicators
    indicator_score = min(100.0, (raw_conf / max_possible) * 100)

    # ── RR QUALITY SCORE (20%) ─────────────────────────────────────────
    rr = signal.risk_reward
    if rr >= 5.0:   rr_score = 100.0
    elif rr >= 4.0: rr_score = 90.0
    elif rr >= 3.0: rr_score = 75.0
    elif rr >= 2.0: rr_score = 50.0
    else:           rr_score = 0.0
    # Penalize if SL is abnormally wide (> 2x ATR)
    sl_distance = abs(signal.entry_price - signal.stop_loss)
    if sl_distance > (2.0 * signal.atr_14):
        rr_score *= 0.8

    # ── SENTIMENT ALIGNMENT SCORE (15%) ────────────────────────────────
    sent = signal.sentiment
    direction_str = signal.direction.value.lower()  # "long" or "short"
    if sent.high_impact_active:
        sentiment_score = 25.0  # caution during shock events
    elif (direction_str == "long" and sent.direction == "bullish") or \
         (direction_str == "short" and sent.direction == "bearish"):
        sentiment_score = 60.0 + (sent.intensity * 0.4)  # 60-100
    elif sent.direction == "neutral":
        sentiment_score = 50.0
    else:
        sentiment_score = max(0.0, 30.0 - (sent.intensity * 0.3))  # 0-30

    # ── MARKET STRUCTURE SCORE (10%) ───────────────────────────────────
    snap = signal  # indicators embedded in CandidateSignal
    structure_score = 0.0
    if "BOS" in signal.indicators_fired:      structure_score += 40.0
    if "CHOCH" in signal.indicators_fired:    structure_score += 35.0
    if "liquidity_sweep" in signal.indicators_fired: structure_score += 25.0
    structure_score = min(100.0, structure_score)

    # ── REGIME BONUS (5%) ──────────────────────────────────────────────
    regime = signal.regime
    trend_signals = {"EMA_cross", "EMA_stack", "BOS", "trendline_break"}
    reversal_signals = {"RSI_oversold", "RSI_overbought", "CCI_reversal", "CHOCH"}
    fired_set = set(signal.indicators_fired)
    is_trend_signal = bool(fired_set & trend_signals)
    is_reversal_signal = bool(fired_set & reversal_signals)

    if regime == Regime.TRENDING and is_trend_signal:      regime_bonus = 100.0
    elif regime == Regime.RANGING and is_reversal_signal:  regime_bonus = 80.0
    else:                                                  regime_bonus = 0.0

    # ── FINAL WEIGHTED SCORE ───────────────────────────────────────────
    total = (
        mtf_score       * 0.25 +
        indicator_score * 0.25 +
        rr_score        * 0.20 +
        sentiment_score * 0.15 +
        structure_score * 0.10 +
        regime_bonus    * 0.05
    )

    # ── HARD DISQUALIFIERS ─────────────────────────────────────────────
    disqualified = False
    disqualify_reason = None
    if signal.regime == Regime.SHOCK:
        disqualified, disqualify_reason, total = True, "Market shock active", 0.0
    elif signal.risk_reward < 2.0:
        disqualified, disqualify_reason, total = True, "RR below minimum 2.0", 0.0
    elif mtf_score < 40:
        disqualified, disqualify_reason, total = True, "MTF not aligned", 0.0
    elif not signal.mtf.is_valid:
        disqualified, disqualify_reason, total = True, "Missing 1h+4h alignment", 0.0

    # ── TIER ASSIGNMENT ────────────────────────────────────────────────
    if disqualified or total < 60:  tier = AlertTier.DISCARD
    elif total < 75:                tier = AlertTier.LOG_ONLY
    elif total < 85:                tier = AlertTier.WATCH
    else:                           tier = AlertTier.HIGH

    return ConfidenceBreakdown(
        mtf_score=round(mtf_score, 1),
        indicator_score=round(indicator_score, 1),
        rr_score=round(rr_score, 1),
        sentiment_score=round(sentiment_score, 1),
        structure_score=round(structure_score, 1),
        regime_bonus=round(regime_bonus, 1),
        total=round(total, 1),
        tier=tier,
        disqualified=disqualified,
        disqualify_reason=disqualify_reason,
    )
```

---

## SECTION 8 — Gemini Integration

```python
# src/gemini/prompts.py
# ALL prompts live here. Never write prompts inside agents.

SIGNAL_SYNTHESIS_PROMPT = """
You are a professional trading analyst writing a concise signal brief.
You receive a fully-analyzed trading setup. Your job is to write a clear, factual narrative.

RULES:
- Do NOT recalculate or override: entry, stop_loss, take_profit, risk_reward, or confidence_score
- These are calculated by the system and are definitive
- Do NOT add new price levels the system didn't calculate
- Write in factual, professional tone — no hype, no guarantees
- Flag any contradictions you notice in the indicators
- Keep narrative under 200 words

INPUT DATA:
Asset: {asset}
Direction: {direction}
Entry: {entry}
Stop Loss: {stop_loss}
Take Profit: {take_profit}
Risk/Reward: {risk_reward}
Confidence: {confidence_total}%

Indicators Fired: {indicators_fired}
Timeframe: {timeframe}
MTF Alignment: {mtf_aligned_timeframes}
Market Regime: {regime}
Sentiment: {sentiment_direction} (score: {sentiment_score}/100)
High-Impact News Active: {high_impact_active}

Confidence Breakdown:
  MTF Alignment: {mtf_score}/100
  Indicator Confluence: {indicator_score}/100
  Risk/Reward Quality: {rr_score}/100
  Sentiment Alignment: {sentiment_align_score}/100
  Market Structure: {structure_score}/100
  Regime Bonus: {regime_bonus}/100

OUTPUT FORMAT (JSON only, no markdown):
{{
  "narrative": "2-4 sentence explanation of WHY this setup is valid",
  "summary_line": "one sentence, 15 words max, e.g. BTCUSDT LONG: RSI+MACD+EMA aligned on 4h with bullish sentiment",
  "warnings": ["list of any contradictions or risk factors you notice"],
  "key_reason": "single most important reason for this signal"
}}
"""

NEWS_CLASSIFICATION_PROMPT = """
Classify this news article for trading relevance.
Respond with JSON only. No other text.

Article title: {title}
Article summary: {summary}
Source: {source}

Output format:
{{
  "sentiment": "bullish" | "bearish" | "neutral",
  "intensity": 0-100,
  "assets_affected": ["BTC", "ETH", "USD", "EUR", ...],
  "event_type": "rate_decision" | "etf_news" | "regulatory" | "hack" | "macro" | "earnings" | "general",
  "high_impact": true | false,
  "reason": "one sentence why"
}}

High impact = true for: Fed rate decisions, CPI/inflation data, ETF approvals/rejections, major exchange hacks, regulatory bans
"""

REGIME_CLASSIFICATION_PROMPT = """
Classify the current market regime for {asset} based on this indicator data.
Respond with JSON only.

ADX: {adx}
ATR_14: {atr_14}
ATR_14_avg_20: {atr_avg}
Price_vs_EMA_200: {price_ema_pct}%
Recent_high_impact_news: {news_active}

Output:
{{
  "regime": "trending" | "ranging" | "shock",
  "confidence": 0-100,
  "reason": "one sentence"
}}

trending: ADX > 25, clear EMA direction, ATR normal
ranging: ADX < 20, price oscillating around EMA, low ATR
shock: ATR > 2x average OR high_impact_news active within 30min
"""
```

```python
# src/gemini/client.py
# Claude Code: implement this wrapper

import google.generativeai as genai
import asyncio
import json
from loguru import logger
from src.gemini.rate_limiter import GeminiRateLimiter

class GeminiClient:
    """
    Wrapper for Gemini API. Handles retries, rate limiting, and JSON parsing.
    Uses Flash for synthesis, Flash-Lite for news classification.
    """

    def __init__(self, api_key: str):
        genai.configure(api_key=api_key)
        self.flash = genai.GenerativeModel("gemini-2.5-flash")
        self.flash_lite = genai.GenerativeModel("gemini-2.5-flash-lite")
        self.rate_limiter = GeminiRateLimiter()

    async def synthesize_signal(self, prompt: str) -> dict:
        """Call Flash for signal narrative. Returns parsed JSON dict."""
        await self.rate_limiter.acquire("flash")
        try:
            response = await asyncio.to_thread(
                self.flash.generate_content,
                prompt,
                generation_config={"temperature": 0.3, "max_output_tokens": 500}
            )
            return self._parse_json_response(response.text)
        except Exception as e:
            logger.error(f"Gemini Flash synthesis failed: {e}")
            return {"narrative": "Signal synthesis unavailable", "warnings": [], "summary_line": "", "key_reason": ""}

    async def classify_news(self, prompt: str) -> dict:
        """Call Flash-Lite for news classification. Returns parsed JSON dict."""
        await self.rate_limiter.acquire("flash_lite")
        try:
            response = await asyncio.to_thread(
                self.flash_lite.generate_content,
                prompt,
                generation_config={"temperature": 0.1, "max_output_tokens": 200}
            )
            return self._parse_json_response(response.text)
        except Exception as e:
            logger.error(f"Gemini Flash-Lite classification failed: {e}")
            return {"sentiment": "neutral", "intensity": 0, "assets_affected": [], "high_impact": False}

    def _parse_json_response(self, text: str) -> dict:
        """Strip markdown fences and parse JSON safely."""
        cleaned = text.strip()
        if cleaned.startswith("```"):
            cleaned = cleaned.split("```")[1]
            if cleaned.startswith("json"):
                cleaned = cleaned[4:]
        try:
            return json.loads(cleaned.strip())
        except json.JSONDecodeError as e:
            logger.warning(f"JSON parse failed: {e}. Raw: {text[:200]}")
            return {}
```

---

## SECTION 9 — Signal Gate Logic

```python
# src/core/signal_gate.py
# Claude Code: implement these gate functions exactly.
# These run BEFORE any LLM call. Pure Python, no AI.

import hashlib
from datetime import datetime, timedelta
from src.core.models import CandidateSignal, Direction, Regime
from src.core.state_store import StateStore

class SignalGate:
    """
    Hard gates that must ALL pass before emitting a CandidateSignal.
    If any gate fails, signal is discarded immediately, no LLM called.
    """

    def __init__(self, store: StateStore):
        self.store = store

    async def passes_all_gates(
        self,
        asset: str,
        direction: Direction,
        indicators_fired: list[str],
        rr: float,
        mtf_valid: bool,
        regime: Regime,
    ) -> tuple[bool, str]:
        """
        Returns (passed: bool, reason: str)
        reason is populated only on failure.
        """

        # Gate 1: Minimum indicator count
        if len(indicators_fired) < 3:
            return False, f"Only {len(indicators_fired)} indicators aligned (need 3+)"

        # Gate 2: Risk/Reward hard minimum
        if rr < 2.0:
            return False, f"RR {rr:.2f} below minimum 2.0"

        # Gate 3: MTF alignment required
        if not mtf_valid:
            return False, "1h and 4h timeframes not aligned"

        # Gate 4: Regime check
        if regime == Regime.SHOCK:
            return False, "Market in shock regime — no signals during news events"

        # Gate 5: Cooldown check (Redis TTL lock)
        cooldown_key = f"cooldown:{asset}:{direction.value}"
        if await self.store.exists(cooldown_key):
            return False, f"{asset} {direction.value} in cooldown period"

        # Gate 6: Deduplication
        dedup_hash = self._make_dedup_hash(asset, direction, indicators_fired)
        dedup_key = f"signal_dedup:{dedup_hash}"
        if await self.store.exists(dedup_key):
            return False, "Duplicate signal already delivered"

        # Gate 7: Daily signal cap
        daily_count = await self.store.get("daily_signal_count") or 0
        if int(daily_count) >= 20:
            return False, "Daily signal cap reached (20)"

        return True, ""

    async def set_cooldown(self, asset: str, direction: Direction, hours: int = 4):
        """Lock this asset+direction for N hours after a signal fires."""
        key = f"cooldown:{asset}:{direction.value}"
        await self.store.set(key, "1", ttl_seconds=hours * 3600)

    async def mark_delivered(self, asset: str, direction: Direction, indicators: list[str]):
        """Prevent redelivery of the same signal pattern."""
        dedup_hash = self._make_dedup_hash(asset, direction, indicators)
        await self.store.set(f"signal_dedup:{dedup_hash}", "1", ttl_seconds=86400)

    def _make_dedup_hash(self, asset: str, direction: Direction, indicators: list[str]) -> str:
        content = f"{asset}:{direction.value}:{sorted(indicators)}"
        return hashlib.md5(content.encode()).hexdigest()[:12]
```

---

## SECTION 10 — Telegram Alert Format

```python
# src/utils/formatters.py
# Claude Code: implement this formatter.
# This is what you receive on your phone — make it clear and readable.

def format_high_alert(signal: ApprovedSignal) -> str:
    s = signal.candidate
    c = signal.confidence
    tier_emoji = "🔴" if signal.tier == AlertTier.HIGH else "🟡"

    indicators_str = " · ".join(s.indicators_fired)
    warnings_str = "\n".join(f"  ⚠️ {w}" for w in signal.warnings) if signal.warnings else "  None"
    tf_str = " · ".join(s.mtf.aligned_timeframes)

    msg = f"""
{tier_emoji} *{signal.tier.value} CONFIDENCE SIGNAL*
━━━━━━━━━━━━━━━━━━━━━━

📊 *{s.asset}* — {s.direction.value}
🕐 Trigger: `{s.timeframe}` | MTF: `{tf_str}`

💰 *Levels*
  Entry:   `{s.entry_price:.5g}`
  Stop:    `{s.stop_loss:.5g}`
  Target:  `{s.take_profit:.5g}`
  RR:      `{s.risk_reward:.1f}:1`

📈 *Confidence: {c.total:.0f}%*
  MTF Align:    {c.mtf_score:.0f}/100
  Indicators:   {c.indicator_score:.0f}/100
  RR Quality:   {c.rr_score:.0f}/100
  Sentiment:    {c.sentiment_score:.0f}/100
  Structure:    {c.structure_score:.0f}/100

🔍 *Signals Fired*
  {indicators_str}

📰 *Sentiment*
  {s.sentiment.direction.upper()} (intensity: {s.sentiment.intensity:.0f}/100)
  {"⚡ HIGH IMPACT NEWS ACTIVE" if s.sentiment.high_impact_active else ""}

📝 *Analysis*
_{signal.narrative}_

⚠️ *Warnings*
{warnings_str}

🕐 _{s.timestamp.strftime("%Y-%m-%d %H:%M UTC")}_
━━━━━━━━━━━━━━━━━━━━━━
_This is not financial advice. DYOR._
""".strip()
    return msg
```

---

## SECTION 11 — Docker Compose

```yaml
# docker-compose.yml

version: "3.9"

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    restart: unless-stopped

  atis:
    build: .
    depends_on:
      - redis
    env_file:
      - .env
    volumes:
      - ./db:/app/db
      - ./logs:/app/logs
    restart: unless-stopped
    command: python scripts/run_system.py

volumes:
  redis_data:
```

```dockerfile
# Dockerfile

FROM python:3.11-slim

# TA-Lib requires build dependencies
RUN apt-get update && apt-get install -y \
    gcc g++ make wget \
    && wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz \
    && tar -xzf ta-lib-0.4.0-src.tar.gz \
    && cd ta-lib && ./configure --prefix=/usr && make && make install \
    && cd .. && rm -rf ta-lib* \
    && apt-get clean

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN mkdir -p db logs

CMD ["python", "scripts/run_system.py"]
```

---

## SECTION 12 — Build Order for Claude Code

**Tell Claude Code to build in exactly this order. Do not skip phases.**

### Phase 1 — Foundation (Session 1–2)
```
1. Create full directory structure
2. Create CLAUDE.md, .env.example, .claudeignore
3. Install requirements.txt (verify TA-Lib compiles)
4. Implement src/core/models.py (all dataclasses)
5. Implement src/core/state_store.py (Redis wrapper)
6. Implement src/core/event_bus.py (Redis pub/sub)
7. Implement db/database.py + db/models.py (SQLite schema)
8. Write tests/fixtures/sample_ohlcv.json (30 candles BTCUSDT 1h)
```

### Phase 2 — Indicators (Session 3)
```
1. Implement src/indicators/momentum.py (RSI, MACD, CCI)
2. Implement src/indicators/trend.py (EMA stack, BOS detection)
3. Implement src/indicators/volatility.py (ATR, Bollinger)
4. Implement src/indicators/volume.py (volume ratio, sweep detection)
5. Write tests for every indicator function using sample_ohlcv.json
6. Run pytest — must be 100% passing before proceeding
```

### Phase 3 — Intelligence Core (Session 4)
```
1. Implement src/core/regime.py (market regime classifier)
2. Implement src/core/confidence.py (exact formula from Section 7)
3. Implement src/core/signal_gate.py (all 7 gates from Section 9)
4. Write tests for confidence.py: test each component, test hard disqualifiers
5. Write tests for signal_gate.py: test pass case and each individual fail case
```

### Phase 4 — Gemini Layer (Session 5)
```
1. Implement src/gemini/rate_limiter.py
2. Implement src/gemini/client.py (from Section 8)
3. Implement src/gemini/prompts.py (from Section 8)
4. Test Gemini connection with a simple hello-world call
5. Test news classification prompt with a sample article
6. Test synthesis prompt with a mock CandidateSignal
```

### Phase 5 — Agents (Session 6–7)
```
1. Implement src/agents/base_agent.py (abstract base, lifecycle methods)
2. Implement src/agents/data_agent.py
   - ccxt WebSocket connection for BTCUSDT 1h only first
   - On candle close: compute indicators, update Redis
   - Run signal_gate.check(), emit CandidateSignal if passes
3. Implement src/agents/news_agent.py
   - APScheduler polls CryptoPanic every 5 minutes
   - Sends to Gemini Flash-Lite for classification
   - Writes SentimentScore to Redis with TTL
4. Implement src/agents/orchestrator.py
   - Subscribes to CandidateSignal events
   - Pulls sentiment from Redis
   - Calls synthesis_agent
   - Routes to alert_agent if confidence passes
5. Implement src/agents/synthesis_agent.py
   - Builds prompt from CandidateSignal
   - Calls GeminiClient.synthesize_signal()
   - Returns ApprovedSignal
6. Implement src/agents/alert_agent.py
   - Formats message using formatters.py
   - Sends to Telegram
   - Logs to SQLite
   - Sets cooldown + dedup in Redis
```

### Phase 6 — Integration & Hardening (Session 8)
```
1. Implement scripts/run_system.py (start all agents)
2. Implement scripts/test_signal.py (fire mock signal end-to-end)
3. Run test_signal.py with DRY_RUN=true — verify Telegram message format
4. Add WebSocket heartbeat monitor (alert if no candle in 5min)
5. Set DRY_RUN=false — fire one live signal, verify delivery
6. Add remaining assets: ETHUSDT, SOLUSDT, EURUSD, GBPUSD
7. Add remaining timeframes: 5m, 15m, 4h, 1D
8. Run system for 24 hours — monitor logs
```

---

## SECTION 13 — Prompts to Give Claude Code

Copy and paste these one session at a time.

### Session 1 Prompt:
```
Read CLAUDE.md first. Then create the complete directory structure for the ATIS project as specified. Create all __init__.py files. Create CLAUDE.md, .env.example, .claudeignore, requirements.txt, and docker-compose.yml with the exact content from the spec. Then implement src/core/models.py with all the dataclasses. Do not start on any other files yet.
```

### Session 2 Prompt:
```
Read CLAUDE.md. Implement src/core/state_store.py as an async Redis wrapper using the redis-py async client. It needs: get, set (with optional TTL), exists, delete, increment methods. Then implement src/core/event_bus.py as a Redis pub/sub wrapper with async publish and subscribe methods. Then implement db/database.py with SQLite connection and migrations, and db/models.py with tables for: signal_log, news_log, alert_log. Use aiosqlite.
```

### Session 3 Prompt:
```
Read CLAUDE.md. Implement all four indicator files in src/indicators/: momentum.py (RSI-14, MACD-12/26/9, CCI-20), trend.py (EMA 9/21/50/200, BOS and CHOCH detection, trendline break), volatility.py (ATR-14, Bollinger Bands 20/2), volume.py (volume SMA-20, volume ratio, liquidity sweep detection). Use TA-Lib for all calculations. All functions must accept a list of Candle objects and return the relevant values. Then create tests/fixtures/sample_ohlcv.json with 200 realistic BTCUSDT 1h candles. Then write comprehensive tests in tests/test_indicators.py. Run pytest and fix until 100% passing.
```

### Session 4 Prompt:
```
Read CLAUDE.md. Implement src/core/regime.py: classify market as trending/ranging/shock using ADX + ATR ratio + news flag. Implement src/core/confidence.py using the EXACT weighted formula from CLAUDE.md — do not modify the weights or logic. Implement src/core/signal_gate.py with all 7 gate checks. Then write tests/test_signal_gate.py: test a signal that passes all gates, and one test per gate that fails exactly that one gate. Run pytest.
```

### Session 5 Prompt:
```
Read CLAUDE.md. Implement src/gemini/rate_limiter.py: tracks RPM and RPD for both flash (10 RPM, 250 RPD) and flash_lite (15 RPM, 1000 RPD) models, uses asyncio.sleep to throttle when approaching limits. Implement src/gemini/client.py and src/gemini/prompts.py exactly as specified. Test the Gemini connection: call classify_news() with a sample article about a Fed rate hike, print the result. Then call synthesize_signal() with a mock CandidateSignal for BTCUSDT LONG, print the result.
```

### Session 6 Prompt:
```
Read CLAUDE.md. Implement src/agents/base_agent.py with: abstract start/stop methods, health check, error handling with exponential backoff. Then implement src/agents/data_agent.py: ccxt.pro WebSocket connection to Binance for BTCUSDT 1h, on each candle close compute all indicators, store to Redis, run signal_gate.passes_all_gates(), if passed emit CandidateSignal to event bus. Use DRY_RUN mode: if DRY_RUN=true, log the signal but don't publish. Test with 30 minutes of live data.
```

### Session 7 Prompt:
```
Read CLAUDE.md. Implement src/agents/news_agent.py: APScheduler polls CryptoPanic API every 5 minutes, processes new articles, calls GeminiClient.classify_news() for each, writes SentimentScore to Redis with 1-hour TTL. Then implement src/agents/synthesis_agent.py, src/agents/orchestrator.py, and src/agents/alert_agent.py. Finally implement scripts/run_system.py and scripts/test_signal.py. Run test_signal.py with DRY_RUN=true and verify a properly formatted Telegram message is produced.
```

---

## SECTION 14 — What NOT to Ask Claude Code

Avoid these — they waste tokens and produce wrong results:

- ❌ "Make the system smarter" — too vague
- ❌ "Optimize the confidence score" — only change weights after 200+ real signals
- ❌ "Add more indicators" — more is not better; tune what exists first
- ❌ "Make it predict better" — this system detects patterns, it does not predict
- ❌ "Let Gemini decide the entry price" — always deterministic, never LLM
- ❌ "Connect to my brokerage account" — this system NEVER executes trades
- ❌ "Backtest with historical data" — do this manually after system is live

---

## SECTION 15 — Final Checklist Before Going Live

- [ ] DRY_RUN=false only after receiving at least 3 test alerts in dry run
- [ ] Binance API key has NO trading permissions — spot read-only only
- [ ] Telegram bot token tested, chat ID confirmed
- [ ] Redis running and reachable
- [ ] SQLite db file created with correct schema
- [ ] WebSocket heartbeat monitor tested (kill Redis, verify self-alert fires)
- [ ] Gemini free tier limits respected (check rate_limiter.py logs)
- [ ] At least one full 24h dry run completed without crashes
- [ ] .env never committed to git (check .gitignore)
- [ ] System restarts automatically on crash (docker-compose restart: unless-stopped)

---

*ATIS v1.0 — Build spec complete. Start with Session 1 prompt.*
