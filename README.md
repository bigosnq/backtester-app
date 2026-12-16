# Backtester

A desktop app for replaying historical futures charts and practising trades on a paper account.
Windows 10/11, 64-bit.

## Download

Get **Backtester-Setup-1.0.0.exe** from the [latest release](../../releases/latest) and run it.
Nothing else needs to be installed: the app brings its own Python and its market data.

Windows shows an "unknown publisher" warning the first time, because the setup file is not code-signed.
Choose **More info → Run anyway**.

Sign in with user `admin`, password `admin`.

## What it does

- **Chart** with candles, lines and Heikin Ashi; drawing tools; split layouts; watchlist; regular (RTH) and electronic (ETH) hours.
- **Bar replay** from any point in the history, with price alerts that pause the replay.
- **Paper trading** with market, limit and stop orders, brackets, and realistic fills (slippage, commission, strict limit fills).
- **Sessions**: separate paper accounts, each with its own trades, journal and statistics page.
- **Prop-firm rules** per session: profit target, maximum loss, daily loss limit and maximum position.
- **Pine scripts**: a built-in Pine compiler runs indicators and strategies (not every Pine feature is supported).
- **Strategy sessions** with date-range tests and an input optimiser.
- **News markers** for scheduled US releases and bank holidays.

## Included data

1-second bars for NQ (E-mini Nasdaq-100, December 2020 to December 2026) and ES (E-mini S&P 500, September 2024 to September 2026).

## Your data stays on your computer

Sessions, trades, journals and settings are kept under `%APPDATA%\Backtester\data`. The app runs entirely on your own
computer and all trading in it is simulated: no real orders are sent anywhere.

Uninstalling leaves that folder in place; delete it by hand to remove everything.
