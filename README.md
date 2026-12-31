# Fair Value Calculator MCP server

Hosted [Model Context Protocol](https://modelcontextprotocol.io/) server of
[Fair Value Calculator](https://www.fairvalue-calculator.com). It lets an AI assistant look up
what a listed stock is worth according to our valuation models, instead of estimating a number
from memory.

This repository holds the documentation and the registry manifest (`server.json`). The server
itself is a hosted service; there is nothing to install or run locally, and its source code is
not part of this repository.

| | |
|---|---|
| Endpoint | `https://www.fairvalue-calculator.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with dynamic client registration. A free account is enough. |
| Registry name | `com.fairvalue-calculator/fair-value` |
| Setup guides | <https://www.fairvalue-calculator.com/integrations> |
| Overview | <https://www.fairvalue-calculator.com/mcp> |

## What it covers

Fair value per share, valuation status and a quality score for 40,000+ listed stocks worldwide.
The fair value is blended from several valuation models on reported fundamentals and is
recalculated daily. Method and limits: <https://www.fairvalue-calculator.com/methodology>.

The fair values come from valuation models; they are not prices and not investment advice. Where the data does not
support a figure, the server returns the verdict without a number instead of a weak estimate.

## Not personal investment advice, and what we disclose

- Fair values, quality scores, the buy rules, the sell rule and every status ("On track until", "Sell rule met") are general
  information, calculated by the same fixed rules for every stock. They don't take your goals or finances into account and are
  not personal investment advice, and not a recommendation to buy, sell or hold a stock.
- No company pays for its valuation, and no result is a paid promotion of a stock.
- The owner of Fair Value Calculator holds stocks, which may include stocks valued here; they are valued by the same rules as
  every other stock.
- Fair Value Calculator sells a Pro plan; some functions and higher daily limits need it.

Legal notice: <https://www.fairvalue-calculator.com/legal.php?doc=impressum&lang=en>

## Tools

| Tool | What it does |
|---|---|
| `resolve_stock` | Turns a name, ticker or ISIN into the matching listing, up to five matches. |
| `get_stock_preview` | Verdict, distance to fair value in bands and quality score for one stock, without the exact number. |
| `get_stock_verdict` | Fair value per share with currency, distance to the price, verdict, quality score, data level, uptrend (price one month ago above twelve months ago) and our three buy rules (price at least 10% below fair value, quality score of at least 50, uptrend), with a link to the full analysis. |
| `compare_stocks` | Several stocks side by side with the same values. |
| `check_portfolio` | Checks a whole portfolio in one call: each holding (ISIN, ticker or name, optionally its weight, value or number of shares) with verdict, distance band, quality score and the three buy rules, plus a summary: share of the portfolio below, near and above fair value, median distance band, average quality, largest positions and sectors, overvalued and low-quality holdings. Free: 10 different holdings a day as snapshots; Pro: up to 50 per call with fair values. |
| `get_market_valuation` | How far the stock market as a whole trades above or below its aggregate fair value, with a verdict in words, plus size classes, sectors from the most expensive to the cheapest and continents, each in percent with the number of stocks behind it: the daily figures of the market valuation page, cap-weighted from the fair values. Also how the stock markets did over the last five trading days, what moved them, with the source of each reason, and which industries led and lagged. Pro adds single countries and the industries within a sector. |
| `screen_stocks` | Stocks matching criteria: minimum distance to fair value, minimum quality, sector, region, uptrend only, or exactly the stocks that meet all three buy rules. With Pro also a screener strategy saved on the website (not in ChatGPT yet). |
| `get_watchlist` | Reads the watchlist of the signed-in account, each stock with its verdict, uptrend and the three buy rules; for Pro also the status as on the website: On track until the optimistic fair value, the price from which the sell rule applies, or Sell rule met (the price has reached the optimistic fair value, the quality score is below 50, or the stock has been on the watchlist for five years). |
| `add_to_watchlist` | Adds a stock to the watchlist. With Pro also to one of several named lists, created on request (not in ChatGPT yet). |
| `remove_from_watchlist` | Removes a stock from the watchlist. |
| `set_watchlist_alerts` | Switches the e-mail alerts of the account's watchlist on or off (Pro): an e-mail when the sell rule is met for a stock on it. Also per list, per event (at once, in the Monday letter, monthly or off) and per stock: muted, or with your own price and upside thresholds (not in ChatGPT yet). |
| `suggest_watchlist_stocks` | Suggests up to eight stocks that fit the saved watchlist: priced below fair value, high quality score, not held yet, stocks that meet all three buy rules first, ranked with their correlation to the stocks already on it; can also list alternatives of a similar size to one stock. Changes nothing (Pro). |

The three tools that change the watchlist or alerts ask for separate consent during sign-in.

Free accounts get 3 full valuations with the exact fair value a day (each stock counts once), 30 short valuations a day,
portfolio checks of up to 10 holdings, comparisons of 2 stocks, the top 3 matches per screen and a watchlist of up to 10 stocks.
Pro raises this to up to 50 full and 300 short valuations a day, 50 holdings per portfolio check with the fair value of every
holding, comparisons of up to 5 stocks, 20 matches per screen and a watchlist of up to 500 stocks, and adds email alerts and
watchlist suggestions. The daily count starts again at 00:00 UTC. Current limits and prices:
<https://www.fairvalue-calculator.com/pro>.

## Connect

In any client that supports remote MCP servers, add the endpoint and sign in when prompted:

```
https://www.fairvalue-calculator.com/mcp
```

Claude Code:

```
claude mcp add --transport http fair-value-calculator https://www.fairvalue-calculator.com/mcp
```

Codex:

```
codex mcp add fair-value-calculator --url https://www.fairvalue-calculator.com/mcp
```

Cursor (`.cursor/mcp.json`):

```json
{"mcpServers":{"fair-value-calculator":{"url":"https://www.fairvalue-calculator.com/mcp"}}}
```

Kiro (`.kiro/settings/mcp.json`, or one click:
[Add to Kiro](https://kiro.dev/launch/mcp/add?name=fair-value-calculator&config=%7B%22url%22%3A%22https%3A%2F%2Fwww.fairvalue-calculator.com%2Fmcp%22%7D)):

```json
{"mcpServers":{"fair-value-calculator":{"url":"https://www.fairvalue-calculator.com/mcp"}}}
```

Cline (`cline_mcp_settings.json`):

```json
{"mcpServers":{"fair-value-calculator":{"url":"https://www.fairvalue-calculator.com/mcp","type":"streamableHttp"}}}
```

VS Code: run "MCP: Add Server", choose HTTP and paste the endpoint.

This repository is also a Cursor plugin (`plugins/fair-value-calculator`), which registers the same endpoint.

Gemini CLI (this repository is also a Gemini CLI extension, `gemini-extension.json`):

```
gemini extensions install https://github.com/petz00711/fair-value-calculator-mcp
```

Step-by-step guides for Claude, ChatGPT, Perplexity, Mistral Vibe (Le Chat), Claude Code, Cursor, VS Code and Codex:
<https://www.fairvalue-calculator.com/integrations>.

## Example questions

- "Check my portfolio with Fair Value Calculator. Ask me for my holdings first."
- "What is Apple worth according to Fair Value Calculator?"
- "Which European technology stocks are undervalued right now?"
- "Compare Microsoft, Alphabet and Meta."
- "Add Nestlé to my watchlist."

## Open data

Monthly market valuation datasets (CC BY 4.0):
<https://github.com/petz00711/fvc-open-data>, DOI
[10.5281/zenodo.21639205](https://doi.org/10.5281/zenodo.21639205).

## Support

Questions and problem reports: office@fairvalue-calculator.com, or open an issue here.
Privacy policy: <https://www.fairvalue-calculator.com/legal.php?doc=datenschutz&lang=en>.

## License

The documentation and manifest in this repository are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The hosted service is proprietary and
is used under the terms at <https://www.fairvalue-calculator.com/legal.php?doc=agb&lang=en>.
