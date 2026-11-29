### Hi, I'm Lukas – I build and test trading systems for MetaTrader 5

Electronics technician by trade (test & measurement, medical technology, PLC), developer of automated trading systems in MQL5/C++ in my own project. My focus is not "the next magic EA" but systems that hold up: clean data, reproducible tests and strict risk management.

**Start here:** how I test and build trading systems – [mql5-trading-engineering](https://github.com/ZAX-Mainframe/mql5-trading-engineering)

**What I work on**
- Expert Advisors for MetaTrader 5, mainly gold (XAUUSD) – 6 products in the MQL5 Market
- A gap-free tick database for gold from 2010 to today (~700 million ticks) and my own test pipeline on top of it
- Walk-forward and out-of-sample testing, market-phase analysis, broker-independence checks
- Python + SQL for evaluation, reporting and documentation

**How I test** (short version)
1. Screening over 16+ years of tick data
2. Walk-forward: 3 years optimize, 1 year test, rolling
3. Phase matrix: trend × volatility – a system has to survive more than one market regime
4. Holdout: the last 12 months stay untouched until the end
5. Broker check: same trades on brokers with different server clocks, real ticks, real swap

**This profile** shows how I work – architecture, methods, results and small free building blocks. The source code of my commercial systems stays private.

**Need something built?** Freelance jobs, an idea you want turned into an EA or indicator, or a second opinion on a backtest – send me a message on [MQL5](https://www.mql5.com/en/users/luxvs87).

**Links**
- MQL5 profile: https://www.mql5.com/en/users/luxvs87
- MQL5 products: https://www.mql5.com/en/users/luxvs87/seller
- Free code in the MQL5 Code Base: https://www.mql5.com/en/users/luxvs87/publications
