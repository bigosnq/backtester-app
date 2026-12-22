# Backtester

A desktop app for replaying futures charts, practising trades on a paper account and testing strategies.
Windows 10/11, 64-bit.

## Download

Get **Backtester-Setup-1.2.0.exe** from the [latest release](../../releases/latest) and run it. It needs no administrator.

Windows shows an "unknown publisher" warning the first time, because the setup file is not code-signed.
Choose **More info → Run anyway**.

Sign in with user `admin`, password `admin`.

To write scripts and run strategies the app needs Microsoft's free C++ Build Tools (about 3 GB). Setup offers to install them.
The chart, the replay and paper trading work without them.

## What it does

- **Chart** with candles, lines and Heikin Ashi from 1 second to 1 month; drawing tools; split layouts; watchlist; regular (RTH) and electronic (ETH) hours.
- **Bar replay** from any point in the history, with price alerts that pause the replay. Any closed trade can be replayed too.
- **Paper trading** with market, limit and stop orders, brackets, and realistic fills (slippage, commission, strict limit fills).
- **Sessions**: separate paper accounts, each with its own trades, journal and statistics page.
- **Prop-firm rules** per session, and a payout simulation for strategies.
- **Scripts in C++**: indicators and strategies in the app's own editor, with names that follow Pine and a debugger. Pine itself does not run.
- **Strategy tools**: date-range tests, an optimiser (on the graphics card where it can), walk-forward, comparing tests, and robustness tests.
- **News markers** for scheduled US releases and bank holidays, also readable from scripts.
- **Claude connector (MCP)**: lets Claude or another MCP client use the app on your computer.
- **Appearance**: dark and light themes, accent colours, an optional moving accent line, and candle styles.

## Included data: simulated

The app comes with twelve months of NQ and ES bars and NQ order flow **made by a random process**. They have the shape of real trading days, but
nothing in them happened, and the app marks them *Demo data (simulated)*. Use them to learn the app, not to judge a strategy.

Real market data is licensed and is not included any more. **Import your own**: a CSV file with 1-second or 1-minute bars for NQ or ES, with
*Import data...* on the sessions page.

## Coming from 1.0 or 1.1

1.2 is a new program written in C++. It is installed beside the old one and does not touch it. Sessions and Pine scripts of 1.0 and 1.1 are not
taken over; the old version keeps its sessions under `%APPDATA%\Backtester\data`.

## Your data stays on your computer

Sessions, trades, journals and settings are kept in `userdata` in the app's folder, `%LOCALAPPDATA%\Programs\Backtester Native`. The app runs entirely
on your own computer and all trading in it is simulated: no real orders are sent anywhere.

Removing the app leaves your sessions and imported data in place unless you tick the box that deletes them too.
