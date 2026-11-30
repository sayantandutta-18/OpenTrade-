<div align="center">
⚡ OpenTrade
Watch how big orders move the market.

A simulated limit order book and market impact workbench. Offline-first · Reproducible · Honest about where every number comes from

Show Image Show Image Show Image Show Image

🎯 The idea · 🧠 Key concepts · 🔬 What you will explore · 🚀 Quick start · 📊 Progress · 🗺️ Roadmap · ❓ FAQ

</div>

[!WARNING] Prototype. Not investment advice. Every number in OpenTrade is labelled REAL, CALIBRATED, or SYNTHETIC. Simulated data is never shown as real market data.

🎯 The idea

Imagine you want to buy 10,000 shares of a company. The price on your screen says $100, but you will not pay $100 for all of them. Each share you buy uses up the cheapest offers, so the price climbs as you go. The average price you end up paying is higher than the price you saw.

That extra cost is called market impact, and it is one of the least intuitive parts of trading. Most people learn about it from formulas. OpenTrade lets you watch it happen.

You can:

📉 Place an order of any size and see exactly what it costs you.
📈 Sweep through many sizes and plot how the cost grows.
🔁 Repeat any experiment and get the same result, down to the last number.
🏷️ Always know where a number came from, whether it is real data or a simulation.
🧠 Key concepts explained

Here are the ideas behind the project, in plain language.

📖 The order book

An exchange keeps two lists of orders for each stock:

Bids: people who want to buy, and the highest price they will pay.
Asks: people who want to sell, and the lowest price they will accept.
text
        ASKS (sellers)                 price (ticks)
     ┌──────────────────┐
     │  qty 300  @ 101  │  ← best ask (cheapest offer to buy)
     │  qty 200  @ 102  │
     │  qty 500  @ 103  │
     └──────────────────┘
          ── spread: 1 tick ──  (gap between best bid and best ask)
     ┌──────────────────┐
     │  qty 250  @ 100  │  ← best bid (highest offer to sell)
     │  qty 400  @ 99   │
     │  qty 150  @ 98   │
     └──────────────────┘
        BIDS (buyers)

When someone places a buy order at or above the best ask, it matches and trades. Any unfilled part stays in the book and waits.

⏱️ Price-time priority

If two people offer the same price, the one who arrived first gets filled first. This is called FIFO (first in, first out) within each price level. OpenTrade follows this rule exactly.

🔢 Integer ticks

Prices are stored as whole numbers of "ticks" (the smallest price step), not decimals. For example, if one tick is $0.01, then $100.25 is stored as 10025. This avoids tiny rounding errors that can change which order fills first.

💥 Slippage and market impact
Slippage is the gap between the price you expected (the mid price when you placed the order) and the average price you actually got.
Market impact is the part of slippage caused by your own trade pushing the price.

Empirical studies of real markets often find that impact grows with the square root of order size. Doubling your order does not double the cost; the cost rises more slowly than that. OpenTrade fits this relationship on a log-log chart and reports the exponent with a confidence interval, so you can see whether a simulation matches the pattern.

🌊 Order flow

A real market is never still. Traders keep sending limit orders, market orders, and cancellations. OpenTrade generates this flow with:

Random arrival times (Poisson process) for the basic model.
Trader types: noise traders (random), momentum traders (follow recent moves), and informed traders (know where the price is heading).
Self-exciting bursts (Hawkes process, planned), where one trade makes more trades likely soon after. Real markets show this clustering.
🏦 Market makers

A market maker quotes both a buy and a sell price, and earns the spread. But holding too much stock is risky, so the maker adjusts its quotes based on its inventory. OpenTrade includes an Avellaneda–Stoikov style maker (planned) and splits its profit into spread earned and losses to informed traders.

🔁 Reproducibility

Every run has a seed (a starting number for the random generator) and a saved configuration. The same seed and settings always produce the same trades. Each saved run gets a short fingerprint, so you can prove two experiments used identical settings.

🔬 What you will explore
	Experiment	What you learn
💥	Impact sweep	How cost grows as order size grows, and whether it follows the square-root pattern
⏳	Temporary vs. permanent impact	Whether a price push fades after the trade or stays
📰	News shocks	Whether trading costs rise after a surprise headline, compared with calm periods
🌍	Diversification	Whether "10 stocks" really behaves like 10 independent bets, or more like 3
🧪	Execution strategies	Whether splitting a large order (TWAP, VWAP, participation rate) beats one big trade
🤖	AI analyst and chatbot	Plain-language answers about your results, with citations and no invented numbers
🖼️ What the workbench will look like

These are planned screens, described in the specification. They are not built yet, and no numbers below are real output.

text
┌──────────────────────────────────────────────────────────────┐
│ ⚡ OpenTrade      [ DEMO · seed 42 ]        Prototype banner  │
├──────────────────────────────────────────────────────────────┤
│  🗺️  Universe map      📖 Order book        💥 Impact lab      │
│                                                              │
│  Market order size:  [ 10,000 ]   Side: [ Buy ]   [ Inject ] │
│                                                              │
│  Average fill:  100.42     Mid at arrival: 100.00            │
│  Slippage:      42 bps     Label: 🔵 SYNTHETIC                │
│                                                              │
│  Slippage vs. size (log-log)            Fitted exponent      │
│        ·                                 0.5x  [95% CI]      │
│      ·  ·                                                    │
│    ·                                                         │
└──────────────────────────────────────────────────────────────┘
🛡️ Built to be trusted
🔒 Principle	What it means
🏷️ Honest labels	Every number, chart, and sentence says whether it is REAL, CALIBRATED, or SYNTHETIC.
🔁 Reproducible	Same seed and settings give the same result, every time.
📴 Offline first	Demo mode works with no internet and no API keys.
🔐 Private accounts	Passwords are hashed with Argon2id. Your saved runs belong only to you.
🧱 Clean structure	The core engine has no UI or database code, so it can be tested and reused on its own.
🚀 Quick start

⚠️ The web interface is not built yet. Today you can install the project, configure it, and run the test suite.

1️⃣ Clone and install

bash
git clone https://github.com/sayantandutta-18/OpenTrade-.git
cd OpenTrade-
python -m venv .venv

source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

pip install -e ".[dev]"

2️⃣ Configure

bash
cp .env.example .env

Set OPENTRADE_SECRET_KEY in .env to a random value of at least 32 characters. Everything else has a safe default.

3️⃣ Run the checks

bash
pytest
ruff check .
black --check .
mypy opentrade
📊 Progress
Task	What it covers	Status
T0.1	Project skeleton and tooling	✅ Done
T0.2	Settings loader with validation	✅ Done
T0.3	Database connection and migrations	✅ Done
T0.4	Password rules and Argon2id hashing	✅ Done
T0.5	Registration (same response for every email)	✅ Done
T0.6	Email verification	🔜 Next
🏗️ How it's built

The code is split into layers. Each layer may only depend on the layers below it, and a test checks this.

text
ui/          Streamlit pages                 ⏳ planned
   ↓
services/    Accounts, runs, analysis        ✅ auth, security, errors, clock
   ↓
storage/     SQLite, migrations, queries     ✅ connection, migrations, users table
adapters/    Market data, news, email, AI    ⏳ planned

engine/      Order book, flow, impact        ⏳ planned
             (pure Python: no I/O, no UI)

Security in place today

🔑 Passwords are hashed with Argon2id and are never stored or logged in plain text.
🛡️ Common passwords are rejected using a bundled list of 10,001 entries, checked with a SHA-256 fingerprint.
🧱 Every database query is parameterized, so user input cannot change the SQL.
🙈 Registration responses do not reveal whether an email is already in use.
🗺️ Roadmap
Phase	Focus	Status
0	Foundations and accounts	🟡 In progress
1	Order book and matching engine	⏳
2	Synthetic order flow	⏳
3	Impact experiment and simulator	⏳
4–6	Companies, universe map, profiles	⏳
7–8	Market data and news	⏳
9–15	Shocks, Hawkes flow, market maker, execution, cross-impact	⏳
16–22	AI analyst, validation, performance, chatbot	⏳

The full plan is in opentrade_roadmap.md. The detailed specification is in docs/.

🏷️ Provenance
Label	Meaning
🟢 REAL	Taken from a live or historical data source, with its source and time shown
🟡 CALIBRATED	Simulation settings fitted from real market statistics
🔵 SYNTHETIC	Produced by the simulator or by bundled offline fixtures
❓ FAQ

Is this a trading app? No. It cannot place real orders, and it does not connect to any broker. It is a simulator for learning and research.

Do I need an API key? No. Demo mode runs fully offline. Keys for market data and the AI features are optional and only add live data.

Why do the numbers look different from the real market? Simulations use settings that are set by hand or fitted from data. They show how a model behaves, not what the market will do.

Can I trust the results? Trust the method, not a single number. Re-run with the same seed to check reproducibility, and compare against the labels on every output.

Who is this for? Students of finance and market microstructure, curious investors who want a feel for trading costs, and developers who want a reproducible market sandbox.

⚠️ Disclaimer

OpenTrade is a research and education project. Nothing it produces is financial or investment advice. Do not make real trading decisions based on it.

<div align="center">

⭐ Follow the build. Star the repo to track progress.

</div>
