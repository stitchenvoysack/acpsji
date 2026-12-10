> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Advanced Brokerage Report

Suitable both for intraday trading in diary format and for investing in the format of a detailed advanced Excel report.<br>
The output layout is adapted for A4 printing.

Libraries: polars, orjson, primp, fastexcel, and xlsxturbo <br>
<br>
v. 2.0.1 - old libraries updated (Pandas, httpsx ... ) and replaced with Rust-based Polars, Primp, orjson<br>
v. 2.1.1 - added Finam broker + advanced portfolio analytics<br>
v. 2.2 - portfolio revaluation, cash flows, returns<br>
v. 3.0 - now opens a Tkinter interface for export<br>
v. 4.0 - now outputs a clean report, + Qt interface for the window instead of Tkinter<br>
v. 5.0 - added executable files, removed clutter from the interface, added BCS support.<br>
[v. 6.0](https://github.com/Jeanorochka/moex-trade-diary/releases/tag/v.6) - major user experience improvement

<img width="993" height="696" alt="image" src="https://github.com/user-attachments/assets/eb8e3d5f-9e83-405f-8d02-53491325e939" />
<br>

At the moment, Finam, T-Bank, and BCS are available.

## Launch

In the ready-made [Windows build](https://github.com/Jeanorochka/moex-trade-diary/releases/tag/v.6), open `TradeDiary.exe` by double-clicking. To run from source, execute the following in the project folder:

```bash
uv sync --locked
uv run python main.py
```

If tokens have not yet been configured, the “Broker Tokens” window opens on first launch. Paste your broker token and click “Save”. For BCS, you need a refresh token with read permissions. To analyze an existing file, click “Skip”. Tokens are stored in the user cache, and security requirements are taken into account (hashing, no token leak to the network after the handshake with the broker). To add, replace, or delete a token, click the red gear icon in the upper-right corner.

## File Analytics

Click “File Analytics” in the side menu. A second window opens where you can select an Excel, CSV, or TSV file by path and click “Calculate Analytics”.

Metrics, charts, open positions, and best and worst trades appear directly in this window. No broker connection is required to analyze an existing file. For a clean report, leave its JSON next to it. If the source export does not specify initial capital, you can enter it in the analytics window.

## Report Format

One Excel sheet, all trades, open positions, best and worst, portfolio metrics, and annual extrapolation. At the bottom are a table and chart of results by asset, with open PnL. For open positions, the current price is shown instead of the exit.

Return is calculated from initial capital to total portfolio value, taking deposits and withdrawals into account. Unrealized PnL is already included in the value. The annualized figure shows the current pace; it is not a forecast. If there is not enough history for risk, the metric is marked as an estimate or the cell remains empty.

File name by dates, e.g. `20.10.2025_10.10.2026.xlsx`. All rows remain on one sheet; when printed, it is split across several A4 pages in portrait orientation. Next to it is a complete JSON with data and source reports, if you need it for another engine or backtest.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
