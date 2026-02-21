# CLAUDE.md - Delta Liquidity Scalper (DLS)

**Project Name:** Delta Liquidity Scalper (DLS)
**Version:** 1.0
**Created for:** FundingPips Phase 1 & Live Scalping (BTC & SOL)
**Timeframe:** 5min / 15min (Entry) + 1H (Bias)
**Goal:** High-probability scalps (15-60 min holds) with 1:2.5+ RR using Order Flow + Liquidity

---

## Table of Contents

1. [Strategy Overview](#1-strategy-overview)
2. [Full Trading Rules](#2-full-trading-rules)
3. [Risk Management Framework](#3-risk-management-framework)
4. [Indicators & Tools Required](#4-indicators--tools-required)
5. [Trade Execution Workflow](#5-trade-execution-workflow)
6. [Session Windows](#6-session-windows)
7. [FundingPips Phase Rules](#7-fundingpips-phase-rules)
8. [Journaling & Review](#8-journaling--review)
9. [Project Structure](#9-project-structure)
10. [Development Conventions](#10-development-conventions)
11. [AI Assistant Guidelines](#11-ai-assistant-guidelines)

---

## 1. Strategy Overview

**Name:** Delta Liquidity Scalper (DLS)
**Style:** Intraday Scalping (not HFT)
**Core Idea:** Liquidity zones + CVD divergence + OI confirmation se trap avoid karke high RR trades lena.

**Markets:** BTC/USDT Perpetual, SOL/USDT Perpetual (Binance / Bybit / OKX)
**Hold Time:** 15-60 minutes per trade
**Target RR:** 1:2.5 minimum, prefer 1:3+

---

## 2. Full Trading Rules

### 2.1 Bias (1H Chart)

**Bullish Bias**
- Price making HH/HL
- Futures CVD up sloping
- Spot CVD positive or flat
- OI increasing

**Bearish Bias**
- Price making LH/LL
- Futures CVD down sloping
- Spot CVD negative
- OI stable or decreasing

**Neutral** → No trade.

---

### 2.2 Entry Rules (5min/15min)

**Long Entry**
1. Price strong liquidity support zone pe ho (Liquidation Heatmap green/blue)
2. Futures CVD bullish divergence (price LL, CVD HL)
3. Spot CVD positive slope
4. 5min/15min pe bullish rejection candle (pinbar, hammer, engulfing)
5. Funding Rate low positive/neutral

**Short Entry**
1. Price strong liquidity resistance zone pe ho
2. Futures CVD bearish divergence (price HH, CVD LH)
3. Spot CVD negative slope
4. Bearish rejection candle
5. Long/Short Ratio > 1.8 (overcrowded longs)

**Minimum Confluence Required:** At least 4 of 5 conditions must be met before entry.

---

### 2.3 Stop Loss

- **Long:** Recent swing low - 8-12 pips
- **Short:** Recent swing high + 8-12 pips
- **Max risk per trade:** 0.5% of account (Phase 1)
- **Hard stop:** Never widen SL after entry; only move to breakeven or tighten

---

### 2.4 Take Profit

- **TP1:** 1:1.5 RR → 50% position close
- **TP2:** 1:3 RR or next major liquidity zone
- **Optional trailing:** 9 EMA trail after TP1 hit
- **Partial profits:** Always lock 50% at TP1 before trailing the rest

---

### 2.5 Filters (Trade Invalidation)

**Do NOT enter if:**
- High-impact news in next 30 minutes (FOMC, CPI, NFP)
- Funding Rate > +0.05% (longs crowded) for long entries
- Funding Rate < -0.05% (shorts crowded) for short entries
- Volume spike without CVD confirmation (fake breakout risk)
- Spread is abnormally wide (> 2x normal)
- Less than 2 confluence signals present
- Price is mid-range with no clear liquidity level nearby

**Market Condition Filters:**
- Avoid during extremely low volume (weekends, holidays)
- Avoid first 5 minutes of a new session (Asia open spike risk)
- Skip trades if daily range already > 2.5% and price extended

---

### 2.6 Trade Management Rules

**After Entry:**
1. Set SL immediately at entry — no exceptions
2. Move SL to breakeven once TP1 is hit
3. Let TP2 runner follow 9 EMA or trail manually
4. Close manually if CVD reverses sharply against position
5. Never add to a losing trade (no averaging down)

**Early Exit Conditions:**
- CVD divergence breaks down against position
- OI drops sharply while price extends (exhaustion signal)
- Funding Rate flips strongly against position mid-trade
- Major liquidity level breached in opposite direction

---

## 3. Risk Management Framework

### 3.1 Position Sizing

```
Risk Amount = Account Balance × 0.5%
Position Size = Risk Amount / (Entry Price - Stop Loss Price)
```

**Example (BTC @ $65,000, SL 200 pips away, $10,000 account):**
```
Risk Amount = $10,000 × 0.005 = $50
Position Size = $50 / $200 = 0.25 BTC contract equivalent
```

### 3.2 Daily Limits

| Limit | Value |
|-------|-------|
| Max daily loss | 1.5% of account |
| Max trades per day | 5 |
| Max concurrent positions | 2 |
| Max weekly drawdown | 3% |
| Mandatory break after | 3 consecutive losses |

### 3.3 Drawdown Protocol

- **3% drawdown reached:** Stop trading, review journal, resume next day
- **5% drawdown reached:** Full trading pause, strategy review session required
- **FundingPips 5% DD limit:** Never approach within 1% — treat 4% as hard stop

---

## 4. Indicators & Tools Required

### 4.1 TradingView Setup

| Indicator | Purpose | Source |
|-----------|---------|--------|
| CVD (Cumulative Volume Delta) | Spot + Futures divergence | Luxalgo / Custom |
| Liquidation Heatmap | Liquidity zone identification | Coinalyze / Hyblock |
| OI (Open Interest) | Trend confirmation | Exchange data |
| Funding Rate | Sentiment bias check | Coinglass |
| Long/Short Ratio | Crowd positioning | Coinglass |
| 9 EMA | Trailing stop reference | Built-in TradingView |
| Volume Profile (VPVR) | Key value areas | Built-in TradingView |

### 4.2 External Platforms

- **Coinglass:** Funding rates, OI heatmap, L/S ratio
- **Hyblock / Coinalyze:** Liquidation heatmap levels
- **TradingView:** Chart analysis, CVD, EMA
- **Exchange Terminal:** Binance / Bybit order book depth

### 4.3 Chart Layout

```
Layout: 3-panel
Left:   1H chart (Bias determination)
Center: 15min chart (Setup confirmation)
Right:  5min chart (Entry timing)

All charts: CVD overlay, Volume, 9 EMA visible
```

---

## 5. Trade Execution Workflow

### 5.1 Pre-Trade Checklist

```
[ ] 1H bias confirmed (Bullish/Bearish/Neutral)
[ ] Price at valid liquidity zone
[ ] CVD divergence present and confirmed
[ ] OI trend aligns with bias
[ ] Funding Rate within acceptable range
[ ] No high-impact news in next 30 min
[ ] At least 4/5 entry criteria met
[ ] Position size calculated
[ ] SL level identified before entry
```

### 5.2 Entry Sequence

1. **Identify zone** on 1H (key liquidity, swing high/low)
2. **Confirm bias** via CVD + OI on 1H
3. **Wait for price** to reach liquidity zone
4. **Check 15min** for CVD divergence forming
5. **Drop to 5min** for rejection candle confirmation
6. **Verify filters** (funding, news, ratio)
7. **Calculate size** and enter with limit order
8. **Set SL immediately** after fill confirmation

### 5.3 Post-Trade Actions

1. Log entry in journal (zone, reasoning, screenshots)
2. Set TP1 and TP2 orders immediately
3. Set price alert at breakeven level
4. Monitor CVD — exit early if it breaks against position
5. At TP1: Close 50%, move SL to breakeven
6. Let TP2 runner trail or close at target

---

## 6. Session Windows

| Session | Time (UTC) | Characteristics | Priority |
|---------|-----------|----------------|----------|
| Asia | 00:00-08:00 | Low volume, range-bound | Low |
| London Open | 07:00-10:00 | High volatility, liquidity sweeps | High |
| NY Open | 13:00-16:00 | Highest volume, trend continuation | High |
| London-NY Overlap | 13:00-16:00 | Best setups | Highest |
| NY Close | 20:00-22:00 | Reversal patterns common | Medium |

**Best Trading Window:** 07:00-10:00 UTC and 13:00-17:00 UTC

---

## 7. FundingPips Phase Rules

### 7.1 Phase 1 Parameters

| Parameter | Requirement |
|-----------|-------------|
| Profit Target | 8% |
| Max Daily Loss | 5% |
| Max Total Drawdown | 10% |
| Minimum Trading Days | 5 |
| Instruments | BTC, SOL (Crypto pairs allowed) |

### 7.2 DLS Compliance Rules for Phase 1

- **Never risk more than 0.5% per trade** (gives 10-trade buffer before DD limit)
- **Stop at 3% daily loss** (buffer before 5% DD rule triggered)
- **No overnight holds** that could gap against position
- **No news trading** — close positions 30 min before major events
- **Consistency requirement:** Same setup rules every session, no discretionary exceptions

### 7.3 Phase Progression Strategy

```
Week 1: Prove consistency — target 1-2% gain, prioritize rule following
Week 2: Scale up if drawdown < 2% — target 3-4% cumulative
Week 3-4: Conservative finish — protect gains, reach 8% target
```

---

## 8. Journaling & Review

### 8.1 Required Journal Fields Per Trade

```
Date/Time:
Instrument:
Direction (L/S):
Entry Price:
Stop Loss:
TP1 / TP2:
Position Size:
Risk %:
1H Bias:
Zone Type:
CVD Signal:
OI Signal:
Funding Rate at entry:
L/S Ratio at entry:
Confluence Score (x/5):
Entry Candle Type:
Outcome (TP1/TP2/SL/Manual):
Final P&L:
Screenshot: [link]
Notes / Lessons:
```

### 8.2 Weekly Review Protocol

Every Sunday:
1. Review all trades from the week
2. Calculate win rate, average RR, Sharpe estimate
3. Identify the 3 best and 3 worst trades — find pattern
4. Check: Were all 4/5 confluence conditions met on losing trades?
5. Adjust if needed — but do NOT change core rules without 20+ sample size

### 8.3 Performance Benchmarks

| Metric | Target | Minimum Acceptable |
|--------|--------|-------------------|
| Win Rate | 50%+ | 40% |
| Average RR | 1:2.5+ | 1:1.8 |
| Profit Factor | 2.0+ | 1.5 |
| Max Consecutive Losses | <4 | - |
| Monthly Return | 5-10% | 3% |

---

## 9. Project Structure

This repository is the home for tooling, scripts, and documentation supporting the DLS strategy. Expected structure as the project grows:

```
/
├── CLAUDE.md                    # This file — strategy & project guide
├── README.md                    # Public-facing project overview
├── docs/
│   ├── strategy/                # Detailed strategy documentation
│   ├── backtests/               # Backtest results and analysis
│   └── screenshots/             # Trade setup examples
├── scripts/
│   ├── analysis/                # Data analysis scripts
│   ├── alerts/                  # Price/indicator alert scripts
│   └── journal/                 # Journal automation tools
├── data/
│   ├── trades/                  # Trade log CSV/JSON files
│   └── market/                  # Historical market data
├── tools/
│   ├── scanner/                 # Market scanning utilities
│   └── calculator/              # Position sizing calculators
└── tests/                       # Tests for any scripts/tools
```

---

## 10. Development Conventions

### 10.1 Language Preferences

- **Python 3.11+** for data analysis, backtesting, automation scripts
- **JavaScript/TypeScript** for any web-based dashboards or alert UIs
- **Bash** for simple automation and cron-job scripts

### 10.2 Python Standards

```python
# Formatting: Black (line length 88)
# Linting: Ruff or Flake8
# Type hints: Required for all function signatures
# Docstrings: Google-style for public functions

# Example function signature:
def calculate_position_size(
    account_balance: float,
    risk_percent: float,
    entry_price: float,
    stop_loss_price: float,
) -> float:
    """Calculate position size based on fixed risk percentage.

    Args:
        account_balance: Total account value in USD.
        risk_percent: Fraction of account to risk (e.g., 0.005 for 0.5%).
        entry_price: Entry price of the asset.
        stop_loss_price: Stop loss price.

    Returns:
        Position size in base currency units.
    """
    risk_amount = account_balance * risk_percent
    price_risk = abs(entry_price - stop_loss_price)
    return risk_amount / price_risk
```

### 10.3 Data Files

- Trade journals stored as CSV with ISO 8601 timestamps
- Market data stored as Parquet for efficiency
- All raw data committed to `data/` — never delete historical records
- Screenshot filenames: `YYYYMMDD_HHMM_BTCUSDT_LONG.png`

### 10.4 Git Workflow

```bash
# Branch naming
feature/add-position-calculator
fix/journal-import-bug
data/backtest-2024-q4
docs/update-strategy-filters

# Commit message format
feat: add CVD divergence scanner
fix: correct position sizing formula for fractional contracts
docs: update entry rules for SOL
data: add Q1 2025 backtest results
```

### 10.5 Dependencies Management

```bash
# Python
pip install -r requirements.txt
# Pin exact versions in requirements.txt for reproducibility

# Node.js (if applicable)
npm install
# Use package-lock.json — never .npmrc with loose versions
```

---

## 11. AI Assistant Guidelines

This section tells AI assistants (Claude and others) how to work effectively within this project.

### 11.1 Project Context

This project is a **crypto trading strategy system**, not a typical software application. When modifying or extending code:
- Treat **financial calculations with precision** — use `Decimal` not `float` for P&L and position sizing in production scripts
- Never introduce rounding that would increase risk beyond the defined 0.5% per trade
- Always preserve existing trade log data — never overwrite or truncate historical records

### 11.2 Strategy Integrity

The DLS strategy rules are **non-negotiable core logic**. When building tools:
- Do not modify risk percentages without explicit user instruction
- Do not add "convenience" features that bypass the pre-trade checklist
- Alert generation should match exactly the entry criteria in Section 2.2
- Scanner logic must require minimum 4/5 confluence conditions

### 11.3 Code Quality Requirements

- All scripts touching trade data must have unit tests
- Position sizing functions must be tested with edge cases (zero balance, SL = entry price)
- Data pipeline scripts must be idempotent — safe to re-run without duplicating records
- No hardcoded API keys — use environment variables or `.env` files (never commit secrets)

### 11.4 When Asked to Modify Strategy Logic

1. Read the full relevant section in CLAUDE.md first
2. Confirm the change aligns with FundingPips Phase 1 rules (Section 7)
3. If the change would increase risk exposure, explicitly flag this to the user
4. Implement changes with a corresponding update to this CLAUDE.md

### 11.5 Common Tasks & How to Approach Them

| Task | Approach |
|------|---------|
| Add new indicator to scanner | Check Section 2.2 entry rules; add as optional filter, not required |
| Modify RR targets | Update Section 2.4; recalculate expected P&L in backtests |
| Add new instrument | Verify FundingPips allows it (Section 7.1); apply same entry rules |
| Build alert system | Must check all 5 entry conditions; output confluence score |
| Journal automation | Never modify historical entries; append-only operations |
| Backtest a rule change | Require minimum 100 trade sample before drawing conclusions |

### 11.6 Environment Setup (When Code Exists)

```bash
# Clone and setup
git clone <repo-url>
cd Coding

# Python environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt

# Environment variables
cp .env.example .env
# Fill in API keys for Coinglass, exchange APIs, etc.

# Run tests
pytest tests/

# Lint and format
ruff check .
black .
```

### 11.7 Do Not

- Do not hallucinate market data or invent historical trade results
- Do not suggest increasing position size beyond 0.5% risk without user explicitly asking
- Do not add complexity (extra indicators, ML models, etc.) unless explicitly requested
- Do not modify the core confluence requirement (4/5 conditions) without explicit instruction
- Do not commit `.env` files, API keys, or personal account data

---

## Appendix A: Glossary

| Term | Definition |
|------|-----------|
| CVD | Cumulative Volume Delta — net difference between buy and sell volume |
| OI | Open Interest — total outstanding perpetual contracts |
| Funding Rate | Periodic payment between longs and shorts to keep perp price near spot |
| L/S Ratio | Long/Short Ratio — ratio of traders holding long vs short positions |
| Liquidation Heatmap | Visual map of price levels with clustered liquidation orders |
| HH/HL | Higher High / Higher Low (bullish structure) |
| LH/LL | Lower High / Lower Low (bearish structure) |
| RR | Risk:Reward Ratio |
| DD | Drawdown |
| Confluence | Multiple independent signals agreeing on the same trade direction |
| Pinbar | Candle with long wick and small body indicating rejection |
| VPVR | Volume Profile Visible Range |

---

## Appendix B: Quick Reference Card

```
BEFORE EVERY TRADE — RUN THIS:
================================
1H Bias:         Bullish / Bearish / Neutral
Price at Zone?   Yes / No
CVD Divergence?  Yes / No
OI Confirms?     Yes / No
Candle Pattern?  Yes / No
Funding OK?      Yes / No

Confluence: _/5  (Need 4+ to enter)

SL = _______  Risk = _______ %
TP1 = _______ (1:1.5 RR, 50% close)
TP2 = _______ (1:3 RR or next zone)
Size = _______ contracts

News next 30 min? If YES → SKIP
================================
```

---

*Last updated: 2026-02-21*
*Strategy version: DLS 1.0*
*Next review: After 20 live trades completed*
