<div align="center">

# ⚡ OpenTrade

### See how big orders move the market.

A simulated limit order book and market impact workbench.
Offline-first · Reproducible · Honest about where every number comes from.

[![Status](https://img.shields.io/badge/status-in%20development-orange)](#-progress)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](#-quick-start)
[![License](https://img.shields.io/badge/license-TBD-lightgrey)](#-license)

**[Quick start](#-quick-start) · [What it does](#-what-it-does) · [How it works](#-how-it-works) · [Provenance](#️-provenance) · [Progress](#-progress) · [Roadmap](#️-roadmap) · [FAQ](#-faq)**

</div>

> [!WARNING]
> **Prototype. Not investment advice.** Every number in OpenTrade is labelled `REAL`, `CALIBRATED`, or `SYNTHETIC`. Simulated data is never presented as real market data.

---

## 📑 Contents

- [🎯 The idea](#-the-idea)
- [🧭 Who it is for](#-who-it-is-for)
- [✨ What it does](#-what-it-does)
- [🧠 Key concepts](#-key-concepts)
- [⚙️ How it works](#️-how-it-works)
- [🏷️ Provenance](#️-provenance)
- [🏗️ Architecture](#️-architecture)
- [🚀 Quick start](#-quick-start)
- [🔧 Configuration](#-configuration)
- [🧪 Testing and quality](#-testing-and-quality)
- [🔐 Security](#-security)
- [📊 Progress](#-progress)
- [🗺️ Roadmap](#️-roadmap)
- [📚 Documentation](#-documentation)
- [🤝 Contributing](#-contributing)
- [📖 Glossary](#-glossary)
- [❓ FAQ](#-faq)
- [📄 License](#-license)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 🎯 The idea

Suppose you want to buy 10,000 shares. The screen shows $100, but you will not pay $100 for all of them. Each share you buy uses up the cheapest sell offers, so the price climbs as you go. The average price you pay ends up higher than the price you saw.

That extra cost is called **market impact**. Most people learn about it from formulas and never see it happen. **OpenTrade is built so you can watch it happen**, run the experiment yourself, change one setting, and see what moves.

The project is deliberately honest. A simulation can show how a model behaves. It cannot tell you what the real market will do, so OpenTrade labels every result with where it came from.

---

## 🧭 Who it is for

| Audience | What they get from OpenTrade |
|---|---|
| 🎓 **Students** of finance and market microstructure | See the square-root law and price-time priority working on a real order book |
| 📈 **Curious investors** | A feel for what large orders actually cost, and how liquidity changes between stocks |
| 🧑‍💻 **Developers and quants** | A small, tested, reproducible market sandbox with clean layers |
| 🔬 **Researchers** | Seeded, fingerprinted runs that can be re-run and compared |

---

## ✨ What it does

| | Feature | What you can do | Status |
|---|---|---|---|
| 🔐 | **Accounts** | Register, verify your email, log in, reset a forgotten password | 🟡 Registration done |
| 📖 | **Order book** | Watch bids and asks match with price-time priority | ⏳ Planned |
| 🌊 | **Order flow** | Generate random orders with realistic arrival and placement | ⏳ Planned |
| 💥 | **Impact lab** | Sweep order sizes and fit the cost curve on a log-log chart | ⏳ Planned |
| 🔀 | **Execution lab** | Compare splitting a big order (TWAP, VWAP, participation) against one trade | ⏳ Planned |
| 🏦 | **Market maker** | See how a quoting market maker earns the spread and loses to informed traders | ⏳ Planned |
| 🌍 | **Universe map** | Browse companies by headquarters and build a comparison of up to 6 | ⏳ Planned |
| 📊 | **Diversification** | Check whether "10 stocks" really behave like 10 independent bets | ⏳ Planned |
| 📰 | **Market data and news** | Quotes, price history, and headlines, with a demo mode that works offline | ⏳ Planned |
| 🤖 | **AI analyst and chat** | Plain-language answers grounded in your saved results, with citations | ⏳ Planned |
| 🔁 | **Saved runs** | Save any experiment with its settings, seed, and fingerprint, and re-run it later | ⏳ Planned |

---

## 🧠 Key concepts

Every concept below is explained in plain language. Click a topic to open it.

<details>
<summary><b>📖 The order book</b></summary>

<br>

An exchange keeps two lists for each stock:

- **Asks:** sellers, and the lowest price each will accept.
- **Bids:** buyers, and the highest price each will pay.

The **best ask** is the cheapest offer to buy. The **best bid** is the highest offer to sell. The gap between them is the **spread**.

| Side | Price (ticks) | Quantity | Note |
|---|---:|---:|---|
| Ask | 103 | 500 | |
| Ask | 102 | 200 | |
| Ask | 101 | 300 | **Best ask**: cheapest offer to buy |
| | | | *Spread: 1 tick* |
| Bid | 100 | 250 | **Best bid**: highest offer to sell |
| Bid | 99 | 400 | |
| Bid | 98 | 150 | |

A buy order priced at or above the best ask **matches** immediately and trades. Any part that does not fill stays in the book and waits for a match.

</details>

<details>
<summary><b>⏱️ Price-time priority</b></summary>

<br>

When two orders sit at the same price, the one that arrived first fills first. This is **FIFO** (first in, first out) within each price level. OpenTrade follows this rule exactly, so the same sequence of orders always produces the same trades.

</details>

<details>
<summary><b>🔢 Integer ticks</b></summary>

<br>

Prices are stored as whole numbers of **ticks**, the smallest allowed price step. If one tick is $0.01, then $100.25 is stored as `10025`. Using whole numbers avoids floating-point rounding errors, which could otherwise change which order fills first.

</details>

<details>
<summary><b>💥 Slippage and market impact</b></summary>

<br>

- **Slippage** is the gap between the **mid price** when you placed the order and the average price you actually received.
- **Market impact** is the part of that gap caused by your own trade pushing the price in the direction you are trading.

Worked example:

| Item | Value |
|---|---|
| Mid price when you order | $100.00 |
| Average fill price | $100.42 |
| Slippage per share | $0.42 |
| Slippage in basis points | 42 bps (0.42% of $100) |

Empirical studies of real markets often find that impact grows roughly with the **square root** of order size. Doubling the order does not double the cost. OpenTrade fits this relationship on a log-log chart and reports the exponent with a 95% confidence interval, so you can check whether a simulation follows the pattern.

</details>

<details>
<summary><b>🌊 Order flow</b></summary>

<br>

A real market never stands still. Traders keep placing limit orders, market orders, and cancellations. OpenTrade models this with:

- **Poisson arrivals:** orders arrive at random times with a set average rate. This is the basic model.
- **Power-law placement:** most limit orders sit close to the mid price, and a few sit far away.
- **Trader types:**
  - *Noise traders* trade at random, with no view of the market.
  - *Momentum traders* follow recent price moves.
  - *Informed traders* know roughly where the price is heading.
- **Hawkes bursts (planned):** one trade makes more trades likely soon after, which reproduces the clustering seen in real markets.

</details>

<details>
<summary><b>🏦 Market makers</b></summary>

<br>

A market maker quotes both a buy price and a sell price, and earns the gap between them (the spread). Holding too much stock is risky, so the maker adjusts its quotes according to its **inventory**. If it holds a lot of stock, it lowers its buy price and its sell price to attract buyers.

OpenTrade includes an Avellaneda–Stoikov style market maker (planned). It separates the maker's profit into two parts: **spread earned** from normal trades, and **losses to informed traders** who trade just before the price moves.

</details>

<details>
<summary><b>🔀 Execution strategies</b></summary>

<br>

Splitting a large order can reduce impact, but waiting too long adds timing risk. OpenTrade compares:

| Strategy | Idea |
|---|---|
| Single market order | Trade everything at once |
| TWAP | Spread the order evenly over time |
| VWAP | Spread the order in line with typical volume |
| Participation rate | Trade a fixed share of the volume as it happens |
| Almgren–Chriss | Balance impact cost against timing risk |

Each strategy is ranked by **implementation shortfall**, the total gap between the decision price and what was actually paid.

</details>

<details>
<summary><b>📰 News shocks</b></summary>

<br>

Scheduled or random news events can move the price or change how many orders arrive for a few minutes. OpenTrade compares slippage during calm periods with slippage just after news, with confidence intervals, to see whether trading gets more expensive when information arrives.

</details>

<details>
<summary><b>📊 Diversification and effective holdings</b></summary>

<br>

Holding ten stocks does not mean ten independent bets if they all move together. OpenTrade measures:

- **Average pairwise correlation** between the holdings.
- **Effective holdings:** the inverse of the weights' Herfindahl index. Ten stocks with very uneven weights may behave like three.

The verdict is **well diversified**, **moderate**, or **concentrated**, based on the correlation level and the effective count.

</details>

<details>
<summary><b>🔁 Reproducibility, seeds and fingerprints</b></summary>

<br>

Every simulation starts from a **seed**, the number that initializes the random generator. The same seed and the same settings always produce the same trades.

Each run also gets a **fingerprint**: 12 characters taken from a SHA-256 hash of its settings. Two runs with the same fingerprint used identical settings, so you can prove that a change in results came from a change in method, not from chance.

</details>

---

## ⚙️ How it works

OpenTrade runs in a fixed sequence for every experiment:

| Step | What happens | Where it lives |
|---|---|---|
| 1️⃣ | You choose a stock profile, a seed, and the order sizes to test | `ui/` |
| 2️⃣ | The settings are packed into a configuration and fingerprinted | `config.py` |
| 3️⃣ | The engine builds a simulated order book and generates order flow | `engine/` |
| 4️⃣ | Your market order is injected and its fills are recorded | `engine/` |
| 5️⃣ | Slippage is measured against the mid price at the moment of arrival | `engine/` |
| 6️⃣ | The sweep is fitted on a log-log scale and the exponent is reported | `engine/` |
| 7️⃣ | The result is saved with its settings, seed, provenance, and fingerprint | `storage/` |
| 8️⃣ | Charts and text are shown, each with its provenance label | `ui/` |

Live data (quotes, history, headlines) enters only through `adapters/`, and only when live mode is turned on. In demo mode, nothing leaves your machine.

---

## 🏷️ Provenance

Every output carries one of these labels. This is a core rule of the project, not a styling choice.

| Label | Meaning | Example |
|---|---|---|
| 🟢 `REAL` | Taken from a live or historical data source, with its source and timestamp shown | A stock's closing price from a data provider |
| 🟡 `CALIBRATED` | Simulation settings fitted from real market statistics | Typical spread and depth for a stock |
| 🔵 `SYNTHETIC` | Produced by the simulator or by bundled offline fixtures | Any output of a simulated order book |

If a live source fails, the app falls back to a `SYNTHETIC` value and says so. It never shows stale or simulated data as current real data.

---

## 🏗️ Architecture

The code is split into layers. Each layer may depend only on the layers below it. A test in `tests/test_architecture.py` checks this rule on every run.

| Layer | Responsibility | Status |
|---|---|---|
| `ui/` | Streamlit pages and reusable components | ⏳ Planned |
| `services/` | Accounts, saved runs, analysis, AI features | 🟡 Auth, security, errors, clock |
| `storage/` | SQLite connection, migrations, parameterized queries | ✅ Connection, migrations, users table |
| `adapters/` | Market data, news, email, and LLM providers | ⏳ Planned |
| `engine/` | Order book, order flow, impact, market maker, execution | ⏳ Planned |

**Why the engine is separate:** `engine/` is pure Python. It does no file, network, or database I/O and has no UI code. You can test it, script it, or reuse it without starting the web app.

**Why the database is separate:** all SQL lives in `storage/repositories.py`, and every query uses placeholders, so user input cannot change the SQL.

---

## 🚀 Quick start

> ⚠️ The web interface is not built yet. Right now you can install the project, configure it, and run the automated checks.

**Requirements:** Python 3.11 or later, and Git.

### 1️⃣ Clone and install

**macOS / Linux:**

```bash
git clone https://github.com/sayantandutta-18/OpenTrade-.git
cd OpenTrade-
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/sayantandutta-18/OpenTrade-.git
cd OpenTrade-
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

### 2️⃣ Configure

**macOS / Linux:** `cp .env.example .env`

**Windows:** `copy .env.example .env`

Open `.env` and set `OPENTRADE_SECRET_KEY` to a random value of at least 32 characters. Every other setting has a safe default. The full list is in [Configuration](#-configuration).

### 3️⃣ Run the checks

```bash
pytest -v          # run all tests
ruff check .       # lint
black --check .    # formatting
mypy opentrade     # type checks
```

If all four pass, your setup is correct.

---

## 🔧 Configuration

Settings are read from environment variables, or from `.env`. The app checks them at startup and refuses to start if a required value is missing or invalid.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `OPENTRADE_ENV` | Yes | none | `local`, `staging`, or `production` |
| `OPENTRADE_SECRET_KEY` | Yes | none | Secret for signing tokens. At least 32 characters |
| `OPENTRADE_BASE_URL` | Yes | none | Base URL used to build links in emails |
| `OPENTRADE_DB_PATH` | No | `./data/opentrade.db` | Path to the SQLite database file |
| `OPENTRADE_LOG_LEVEL` | No | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL` |
| `OPENTRADE_ALLOW_LIVE_DATA` | No | `false` | Master switch. When `false`, no live market or news calls are made |
| `MARKET_PROVIDER` | No | `yfinance` | Quote source: `yfinance` or `twelvedata` |
| `TWELVE_DATA_API_KEY` | Only for `twelvedata` | none | API key for Twelve Data |
| `NEWS_FEEDS` | No | built-in list | Comma-separated RSS feed URLs |
| `LLM_PROVIDER` | No | empty | Empty means AI features run in demo mode |
| `LLM_API_KEY` | Only with an LLM | none | API key for the language model |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Staging and production | none | Email server for verification emails |

**Local mode** prints verification emails to the terminal instead of sending them, so you can test the flow without an email server.

Secrets are never printed, logged, or returned by the API.

---

## 🧪 Testing and quality

The test suite runs fully offline. A network blocker in `tests/conftest.py` stops any test from opening a connection, so a test cannot accidentally call a live service.

| Command | What it checks |
|---|---|
| `pytest -v` | Behaviour, against the acceptance criteria |
| `ruff check .` | Common bugs and style problems |
| `black --check .` | Consistent formatting |
| `mypy opentrade` | Type correctness |

**Rules the tests enforce:**

- Every finished task has tests.
- Each test names the acceptance criterion it checks, in its docstring.
- Tests never call a live API. They use fixtures instead.
- The layer rules in the architecture section are checked automatically.

---

## 🔐 Security

| Protection | How it works |
|---|---|
| 🔑 **Password hashing** | Argon2id, with a unique salt per password. Plain passwords are never stored, logged, or returned |
| 🛡️ **Common-password rejection** | Passwords on a bundled list of 10,001 common passwords are refused. The list is checked by SHA-256 |
| 📏 **Password rules** | At least 12 characters, no more than 128, and not equal to your name or email |
| 🙈 **No account enumeration** | Registration returns the same response whether or not an email is already in use |
| 🧱 **SQL safety** | Every query is parameterized, so input cannot change the SQL |
| 🧾 **Safe logging** | Secrets are redacted from logs and from the settings object |
| 🔒 **Per-user data** | Saved runs belong to one account. Other users get "not found", not "forbidden", so they cannot tell whether a record exists |

**Planned:** session cookies with HttpOnly, Secure, and SameSite flags, CSRF protection, login lockout after repeated failures, and IP rate limits.

To report a security issue, please do not open a public issue. See [`docs/SECURITY.md`](docs/SECURITY.md) for the full threat model and how to reach the maintainer.

---

## 📊 Progress

| Task | What it covers | Status |
|---|---|---|
| T0.1 | Project skeleton and tooling | ✅ Done |
| T0.2 | Settings loader with validation | ✅ Done |
| T0.3 | Database connection and migrations | ✅ Done |
| T0.4 | Password rules and Argon2id hashing | ✅ Done |
| T0.5 | Registration with an anti-enumeration response | ✅ Done |
| T0.6 | Email verification | 🔜 Next |

Progress is tracked task by task in [`docs/TASKS.md`](docs/TASKS.md).

---

## 🗺️ Roadmap

The project is built in 22 phases. Each phase ends with a clear "done when" check, so you know when it works.

| Phase | Focus | Status |
|---|---|---|
| 0 | Foundations and accounts | 🟡 In progress |
| 1 | Order book and matching engine | ⏳ |
| 2 | Synthetic order flow | ⏳ |
| 3 | Impact experiment and simulator | ⏳ |
| 4 | Stock universe and search | ⏳ |
| 5 | Universe map | ⏳ |
| 6 | Liquidity profiles and factor radar | ⏳ |
| 7 | Market data panel | ⏳ |
| 8 | News feed | ⏳ |
| 9 | News shocks | ⏳ |
| 10 | Hawkes order flow | ⏳ |
| 11 | Endogenous price | ⏳ |
| 12 | Market maker | ⏳ |
| 13 | Execution lab | ⏳ |
| 14 | Concentration and diversification | ⏳ |
| 15 | Multi-asset cross-impact | ⏳ |
| 16 | AI analyst | ⏳ |
| 17 | Basic assistant | ⏳ |
| 18 | Validation against stylized facts | ⏳ |
| 19 | Performance (event-driven core, Numba) | ⏳ |
| 20 | Interface, tour, and run history | ⏳ |
| 21 | Narrative summary | ⏳ |
| 22 | Full AI chatbot | ⏳ |

The full plan with steps and "done when" checks is in [`opentrade_roadmap.md`](opentrade_roadmap.md).

---

## 📚 Documentation

The complete specification is in [`docs/`](docs/). It is the source of truth for the project.

| Document | What it covers |
|---|---|
| [IDEA.md](docs/IDEA.md) | Why the project exists and what it is not |
| [PRD.md](docs/PRD.md) | Goals, features, scope, and risks |
| [SRS.md](docs/SRS.md) | Numbered functional and non-functional requirements |
| [USER_STORIES.md](docs/USER_STORIES.md) | What users need, as stories |
| [ACCEPTANCE_CRITERIA.md](docs/ACCEPTANCE_CRITERIA.md) | Pass or fail tests for each requirement |
| [TRD.md](docs/TRD.md) | Technology choices and performance targets |
| [SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) | Layers, components, and data flow |
| [DATABASE.md](docs/DATABASE.md) | Tables, columns, and migration rules |
| [API_SPEC.md](docs/API_SPEC.md) | Every endpoint, request, response, and error code |
| [USER_FLOW.md](docs/USER_FLOW.md) | Step-by-step user journeys |
| [UI_UX_GUIDELINES.md](docs/UI_UX_GUIDELINES.md) | Visual and interaction rules |
| [PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md) | Folder and file layout |
| [SECURITY.md](docs/SECURITY.md) | Threat model and controls |
| [TESTING.md](docs/TESTING.md) | Test levels and required tests per phase |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Environments, release steps, and rollback |
| [ENVIRONMENT.md](docs/ENVIRONMENT.md) | Every setting, with defaults |
| [CODING_STANDARDS.md](docs/CODING_STANDARDS.md) | Style, naming, and review rules |
| [AGENTS.md](docs/AGENTS.md) | Rules for AI coding agents working on the repo |
| [TASKS.md](docs/TASKS.md) | Ordered task list with status |
| [DECISIONS.md](docs/DECISIONS.md) | Architecture decision records |
| [CHANGELOG.md](docs/CHANGELOG.md) | Version history |

---

## 🤝 Contributing

Contributions follow the specification, one task at a time.

1. Read [`docs/AGENTS.md`](docs/AGENTS.md) for the rules.
2. Pick the next open task in [`docs/TASKS.md`](docs/TASKS.md).
3. Write the tests first. Name the acceptance criterion each test checks.
4. Make the tests pass, then run `ruff`, `black`, and `mypy`.
5. Update [`CHANGELOG.md`](docs/CHANGELOG.md) and [`TASKS.md`](docs/TASKS.md).

**Before you change anything, note these rules:**

- A new dependency needs an entry in [`DECISIONS.md`](docs/DECISIONS.md).
- A change to a requirement or acceptance criterion needs a new decision record first.
- Do not commit secrets, real passwords, or API keys.
- Do not call a live API from a test.

---

## 📖 Glossary

| Term | Plain meaning |
|---|---|
| **Ask / offer** | A price at which someone will sell |
| **Bid** | A price at which someone will buy |
| **Best bid / best ask** | The highest bid and the lowest ask |
| **Spread** | The gap between the best ask and the best bid |
| **Mid price** | The midpoint between the best bid and best ask |
| **Tick** | The smallest allowed price step |
| **Slippage** | Average price paid minus the expected price, usually in basis points |
| **Basis point (bp)** | One hundredth of a percent, so 42 bps is 0.42% |
| **Market impact** | The part of slippage caused by your own trade |
| **Square-root law** | An empirical pattern where impact grows roughly with the square root of size |
| **Log-log fit** | A straight-line fit on logarithmic axes, used to read off a power-law exponent |
| **FIFO** | First in, first out. The earliest order at a price fills first |
| **Market order** | An order to trade immediately at the best available prices |
| **Limit order** | An order to trade only at a set price or better |
| **IOC / FOK** | Fill immediately or cancel the rest / fill entirely or cancel |
| **Market maker** | A participant who quotes both sides and earns the spread |
| **Informed trader** | A participant who trades before a price move they can anticipate |
| **Herfindahl index** | A concentration measure: the sum of squared shares |
| **Fingerprint** | A short hash of a run's settings, used to check that two runs match |
| **Provenance** | Where a number came from: `REAL`, `CALIBRATED`, or `SYNTHETIC` |

---

## ❓ FAQ

<details>
<summary><b>Is this a trading app?</b></summary>

<br>

No. It cannot place real orders and it does not connect to any broker. It is a simulator for learning and research.

</details>

<details>
<summary><b>Do I need any API key?</b></summary>

<br>

No. Demo mode runs fully offline. The keys for market data and the AI features are optional, and they only add live data when you enable it.

</details>

<details>
<summary><b>Why don't the simulated numbers match the real market?</b></summary>

<br>

A simulation uses settings that are either set by hand or fitted from data. It shows how a model behaves under those settings, not what the market will do next.

</details>

<details>
<summary><b>How do I know a result is trustworthy?</b></summary>

<br>

Run it again with the same seed and check that the fingerprint matches. Then read the label on each output, and read the method. Do not trust a single number on its own.

</details>

<details>
<summary><b>Why not use a real market data feed for everything?</b></summary>

<br>

Full order-book data (every order, every cancel) is expensive and usually restricted. Most free sources give only prices and volumes. OpenTrade uses those for calibration, and simulates the order book itself, so the labels stay honest about which part is real.

</details>

<details>
<summary><b>Can I run it without a database server?</b></summary>

<br>

Yes. The project uses SQLite, which is a single file, so there is nothing to install or run.

</details>

<details>
<summary><b>What is the AI feature allowed to do?</b></summary>

<br>

The AI only explains results that the engine has already computed. It cannot change a number, cannot give investment advice, and cannot take an action without your confirmation.

</details>

---

## 📄 License

No license has been chosen yet. Until one is added, all rights are reserved by the author.

Third-party data: the common-password list comes from the SecLists project, which is released under the MIT license. The license and source are recorded in [`docs/DECISIONS.md`](docs/DECISIONS.md) (ADR-013).

---

## ⚠️ Disclaimer

OpenTrade is a research and education project. Nothing it produces is financial or investment advice, and nothing in it should be used to make real trading decisions.

<div align="center">

**⭐ Star the repository to follow the build.**

</div>
