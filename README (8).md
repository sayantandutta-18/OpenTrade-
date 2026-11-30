<div align="center">

# ⚡ OpenTrade

### See how big orders move the market.

A simulated limit order book and market impact workbench.
Offline-first, reproducible, and honest about where every number comes from.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Tests](https://img.shields.io/badge/tests-passing-brightgreen)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

[Quick start](#-quick-start) · [What it does](#-what-it-does) · [Progress](#-progress) · [Roadmap](#-roadmap) · [Provenance](#-provenance)

</div>

---

> [!WARNING]
> **Prototype. Not investment advice.**
> Every number in OpenTrade is labelled `REAL`, `CALIBRATED`, or `SYNTHETIC`. Simulated data is never shown as real.

---

## 🤔 Why OpenTrade?

Most people learn about market impact from formulas. OpenTrade lets you watch it happen.

- 📉 **See the cost of size.** Inject a market order and measure how far it pushes the price.
- 🔁 **Reproduce everything.** The same seed and settings always give the same result.
- 🏷️ **Know the source.** No simulated number is ever passed off as market data.
- 📚 **Learn by doing.** Built for students, curious investors, and developers.

---

## ✨ What it does

| | Feature | Status |
|---|---|---|
| 🔐 | Accounts: register, verify email, log in, reset password | 🟡 Register done, verify next |
| 📖 | Order book with price-time priority and integer ticks | ⏳ Planned |
| 🌊 | Synthetic order flow (Poisson, power law, trader types) | ⏳ Planned |
| 💥 | Market impact sweep with a log-log fit | ⏳ Planned |
| 🌍 | Company universe, map, and comparison basket | ⏳ Planned |
| 📰 | Market data and news (demo and live modes) | ⏳ Planned |
| 🤖 | AI analyst and chatbot (demo mode works without a key) | ⏳ Planned |

---

## 📊 Progress

| Task | What it covers | Status |
|---|---|---|
| T0.1 | Project skeleton and tooling | ✅ Done |
| T0.2 | Settings loader with validation | ✅ Done |
| T0.3 | Database connection and migrations | ✅ Done |
| T0.4 | Password rules and Argon2id hashing | ✅ Done |
| T0.5 | Registration (same response for every email, ADR-014) | ✅ Done |
| T0.6 | Email verification | 🔜 Next |

Tests cover every finished task. Run them to see the current count:

```bash
pytest -v
```

---

## 🚀 Quick start

> The web interface is not built yet, so there is nothing to open in a browser today. You can run the test suite and the engine code.

**1. Clone and install**

```bash
git clone https://github.com/sayantandutta-18/OpenTrade-.git
cd OpenTrade-
python -m venv .venv

source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

pip install -e ".[dev]"
```

**2. Configure**

```bash
cp .env.example .env
```

Set `OPENTRADE_SECRET_KEY` in `.env` to a random value of at least 32 characters. Everything else has a safe default.

**3. Run the checks**

```bash
pytest
ruff check .
black --check .
mypy opentrade
```

---

## 🏗️ How it's built

The code is split into layers. Each layer can only depend on the layers below it. A test enforces this.

```text
ui/          Streamlit pages               (not built yet)
   ↓
services/    Accounts, runs, analysis      ✅ auth, security, errors
   ↓
storage/     SQLite, migrations, queries   ✅ done
adapters/    Market data, news, email, AI  ⏳ planned

engine/      Order book, flow, impact      ⏳ planned
             (pure Python, no I/O, no UI)
```

**Security in place today**
- 🔑 Passwords are hashed with Argon2id and never stored or logged in plain text.
- 🛡️ Common passwords are rejected using a bundled list of 10,001 entries, checked by SHA-256.
- 🧱 All database queries are parameterized.
- 🙈 Registration responses do not reveal whether an email is already in use.

---

## 🗺️ Roadmap

| Phase | Focus | Status |
|---|---|---|
| 0 | Foundations and accounts | 🟡 In progress |
| 1 | Order book and matching engine | ⏳ |
| 2 | Synthetic order flow | ⏳ |
| 3 | Impact experiment and simulator | ⏳ |
| 4–6 | Companies, map, profiles | ⏳ |
| 7–8 | Market data and news | ⏳ |
| 9–15 | Shocks, Hawkes flow, market maker, execution, cross-impact | ⏳ |
| 16–22 | AI analyst, validation, performance, chatbot | ⏳ |

The full plan is in [`opentrade_roadmap.md`](opentrade_roadmap.md). The detailed specification is in [`docs/`](docs/).

---

## 🏷️ Provenance

| Label | Meaning |
|---|---|
| 🟢 `REAL` | Taken from a live or historical data source, with its source and time shown |
| 🟡 `CALIBRATED` | Simulation parameters fitted from real market statistics |
| 🔵 `SYNTHETIC` | Produced by the simulator or bundled offline fixtures |

---

## ⚠️ Disclaimer

OpenTrade is a research and education project. Nothing it produces is financial or investment advice.
