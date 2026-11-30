

⚡ OpenTrade

Watch how big orders move the market.

A simulated limit order book and market impact workbench.
Offline-first · Reproducible · Honest about where every number comes from

Status: 🟡 In development  |  Phase: 0 of 22  |  Mode: Prototype





[!WARNING]
Prototype. Not investment advice. Every number is labelled REAL, CALIBRATED, or SYNTHETIC. Simulated data is never shown as real market data.



📑 Contents





🎯 Overview



✨ Features



🧠 Core concepts



🏷️ Provenance



🏗️ Architecture



🚀 Quick start



⚙️ Configuration



🧪 Testing and quality



🔐 Security



📊 Progress



🗺️ Roadmap



📚 Documentation



🤝 Contributing



❓ FAQ



📄 License



🎯 Overview

Suppose you want to buy 10,000 shares. The screen says $100, but you will not pay $100 for all of them. Each share you buy uses up the cheapest sell offers, so the price climbs as you go. The average price you pay ends up higher than the price you saw.

That extra cost is called market impact. Most people learn about it from formulas. OpenTrade lets you watch it happen.







Who it is for



What they get





🎓 Students of finance and market microstructure



See the square-root law with their own eyes





📈 Curious investors



A feel for what trading actually costs





🧑‍💻 Developers and researchers



A reproducible, tested market sandbox



✨ Features











Feature



What it does



Status





🔐



Accounts



Register, verify email, log in, reset password



🟡 Register done





📖



Order book



Price-time priority with integer ticks



⏳ Planned





🌊



Order flow



Random arrivals, power-law placement, trader types



⏳ Planned





💥



Impact sweep



Cost vs. order size, with a log-log fit and 95% CI



⏳ Planned





🌍



Universe map



Companies by headquarters, with a 6-company comparison



⏳ Planned





📰



Market data and news



Quotes, history, and headlines, with demo mode



⏳ Planned





🤖



AI analyst and chat



Answers grounded in saved results, with citations



⏳ Planned



🧠 Core concepts

Click any topic to expand it.

📖 The order book




An exchange keeps two lists for each stock. Asks are sellers and their prices. Bids are buyers and their prices. The gap between the best bid and the best ask is the spread.







Side



Price (ticks)



Quantity



Note





Ask



103



500









Ask



102



200









Ask



101



300



Best ask, cheapest offer to buy

















Spread: 1 tick





Bid



100



250



Best bid, highest offer to sell





Bid



99



400









Bid



98



150





A buy order at or above the best ask matches and trades. Any unfilled part stays in the book and waits.



⏱️ Price-time priority




When two orders sit at the same price, the one that arrived first fills first. This is FIFO (first in, first out) within each price level. OpenTrade follows this rule exactly, so the same sequence of orders always gives the same trades.



🔢 Integer ticks




Prices are stored as whole numbers of ticks, the smallest allowed price step. If one tick is $0.01, then $100.25 is stored as 10025. This avoids rounding errors, which can otherwise change which order fills first.



💥 Slippage and market impact








Slippage is the gap between the mid price when you placed the order and the average price you actually got.



Market impact is the part of that gap caused by your own trade pushing the price.

Example: mid price $100.00, average fill $100.42.







Quantity



Value





Slippage



$0.42 per share





In basis points



42 bps (0.42% of $100)

Empirical studies of real markets often find that impact grows roughly with the square root of order size. Doubling the order does not double the cost. OpenTrade fits this relationship on a log-log chart and reports the exponent with a confidence interval, so you can check whether a simulation follows the pattern.



🌊 Order flow




A real market never stands still. Traders keep placing limit orders, market orders, and cancellations. OpenTrade models this with:





Poisson arrivals: random arrival times for the basic model.



Power-law placement: most orders sit close to the mid price, with a few far away.



Trader types: noise traders (random), momentum traders (follow recent moves), and informed traders (know where the price is heading).



Hawkes bursts (planned): one trade makes more trades likely soon after, which reproduces the clustering seen in real markets.



🏦 Market makers




A market maker quotes both a buy and a sell price and earns the spread. Holding too much stock is risky, so it adjusts its quotes according to its inventory. OpenTrade includes an Avellaneda–Stoikov style maker (planned) and separates its profit into spread earned and losses to informed traders.



🔁 Reproducibility




Every run has a seed, the starting value of the random generator, and a saved configuration. The same seed and settings always produce the same trades. Each run also gets a short fingerprint (12 characters, a SHA-256 hash of its settings), so two experiments can be proven to use identical settings.





🏷️ Provenance

Every output carries one of these labels. This is a core rule of the project.







Label



Meaning





🟢 REAL



Taken from a live or historical data source, with its source and timestamp shown





🟡 CALIBRATED



Simulation settings fitted from real market statistics





🔵 SYNTHETIC



Produced by the simulator or by bundled offline fixtures



🏗️ Architecture

The code is split into layers. Each layer may depend only on the layers below it. A test in tests/test_architecture.py enforces this.







Layer



Responsibility



Status





ui/



Streamlit pages and components



⏳ Planned





services/



Accounts, runs, analysis, AI



🟡 Auth, security, errors, clock





storage/



SQLite, migrations, parameterized queries



✅ Connection, migrations, users table





adapters/



Market data, news, email, LLM



⏳ Planned





engine/



Order book, flow, impact, market maker



⏳ Planned

The engine/ layer is pure Python with no I/O and no UI code, so it can be tested and reused on its own.



🚀 Quick start



⚠️ The web interface is not built yet. Today you can install the project, configure it, and run the test suite.

Requirements: Python 3.11 or later, and Git.

1. Clone and install

git clone https://github.com/sayantandutta-18/OpenTrade-.git
cd OpenTrade-
python -m venv .venv

source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows

pip install -e ".[dev]"

2. Configure

cp .env.example .env             # Windows: copy .env.example .env

Set OPENTRADE_SECRET_KEY in .env to a random value of at least 32 characters. Everything else has a safe default.

3. Run the checks

pytest
ruff check .
black --check .
mypy opentrade



⚙️ Configuration

Settings are read from environment variables (or .env) and checked at startup. The app refuses to start if a required value is missing.







Variable



Required



Default



Purpose





OPENTRADE_ENV



Yes



none



local, staging, or production





OPENTRADE_SECRET_KEY



Yes



none



Signs tokens. At least 32 characters





OPENTRADE_BASE_URL



Yes



none



Base URL used in email links





OPENTRADE_DB_PATH



No



./data/opentrade.db



SQLite database file





OPENTRADE_ALLOW_LIVE_DATA



No



false



Master switch for live market and news calls





MARKET_PROVIDER



No



yfinance



Quote source (yfinance or twelvedata)





LLM_PROVIDER



No



empty



Empty means the AI features run in demo mode

Staging and production also require the SMTP_* settings for email. Local mode prints emails to the terminal instead of sending them.



🧪 Testing and quality

Tests run fully offline. A network blocker stops any test from reaching the internet.

pytest -v          # all tests
ruff check .       # lint
black --check .    # formatting
mypy opentrade     # type checks

Every finished task has its own tests, and each test names the acceptance criterion it checks.



🔐 Security







Protection



How it works





🔑 Password hashing



Argon2id. Plain passwords are never stored, logged, or returned





🛡️ Common passwords



Rejected using a bundled list of 10,001 entries, verified by SHA-256





🧱 SQL safety



All queries are parameterized, so user input cannot change the SQL





🙈 No account enumeration



Registration returns the same response whether or not an email exists





🧾 Safe logging



Secrets are redacted from logs and from the settings object

Security issues should be reported privately. See [docs/SECURITY.md](docs/SECURITY.md) for the full threat model.



📊 Progress







Task



What it covers



Status





T0.1



Project skeleton and tooling



✅ Done





T0.2



Settings loader with validation



✅ Done





T0.3



Database connection and migrations



✅ Done





T0.4



Password rules and Argon2id hashing



✅ Done





T0.5



Registration with an anti-enumeration response



✅ Done





T0.6



Email verification



🔜 Next



🗺️ Roadmap







Phase



Focus



Status





0



Foundations and accounts



🟡 In progress





1



Order book and matching engine



⏳





2



Synthetic order flow



⏳





3



Impact experiment and simulator



⏳





4–6



Companies, universe map, profiles



⏳





7–8



Market data and news



⏳





9–15



Shocks, Hawkes flow, market maker, execution, cross-impact



⏳





16–22



AI analyst, validation, performance, chatbot



⏳

The full plan is in [opentrade_roadmap.md](opentrade_roadmap.md).



📚 Documentation

The full specification lives in [docs/](docs/).







Document



What it covers





IDEA.md



Why the project exists





PRD.md



Goals, features, and scope





SRS.md



Functional and non-functional requirements





ACCEPTANCE_CRITERIA.md



Pass or fail tests for every feature





SYSTEM_ARCHITECTURE.md



Layers and data flow





API_SPEC.md



Every endpoint and error code





DATABASE.md



Tables and rules





SECURITY.md



Threat model and controls





TASKS.md



Ordered task list with status





DECISIONS.md



Architecture decision records



🤝 Contributing

This project is built task by task from the specification.





Read [docs/AGENTS.md](docs/AGENTS.md) for the rules.



Pick the next task in [docs/TASKS.md](docs/TASKS.md).



Write the tests first, and name the acceptance criterion each test checks.



Make the tests pass, then run ruff, black, and mypy.



Update CHANGELOG.md and TASKS.md.

Any new dependency needs an entry in DECISIONS.md. Any change to a requirement or acceptance criterion needs a new decision record first.



❓ FAQ

Is this a trading app?




No. It cannot place real orders and does not connect to any broker. It is a simulator for learning and research.



Do I need an API key?




No. Demo mode runs fully offline. The keys for market data and AI are optional and only add live data.



Why don't the numbers match the real market?




Simulations use settings that are either set by hand or fitted from data. They show how a model behaves, not what the market will do.



How do I know a result is trustworthy?




Run it again with the same seed and compare the fingerprint. Then check the label on each output, and read the method rather than trusting a single number.





📄 License

No license has been chosen yet. Until one is added, all rights are reserved by the author.



⚠️ Disclaimer

OpenTrade is a research and education project. Nothing it produces is financial or investment advice. Do not make real trading decisions based on it.



⭐ Star the repository to follow the build.

