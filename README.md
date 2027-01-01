# python-currency-cli

A currency converter for the terminal and for your own scripts, built on **official central bank rates**. Zero dependencies.

```
$ currency convert 100 USD EUR
100 USD = 85.3800 EUR  (rate 0.8538, inverse, ecb 2026-09-02)

$ currency convert 250 GBP INR --bank rbi
$ currency table hmrc
$ currency sources
```

Sources such as `hmrc` and `rbi` need a [free API key](https://allratestoday.com/register) in `ALLRATES_API_KEY`.

Rates come from the [AllRatesToday](https://allratestoday.com/central-bank-rates-api/) endpoint, which republishes each institution's own table once a day: ECB, Federal Reserve, Bank of England, RBI, PBoC, HMRC, US Treasury and 117 more. Every answer tells you whether the rate was **published**, an **inverse**, or a **cross** via the bank's home currency, so you can cite it correctly on an invoice or tax return.

## Use this template

Click **Use this template** on GitHub, or:

```sh
pip install -e .
currency convert 100 USD EUR
python -m unittest
```

## In your own code

```python
from currency_cli import convert, latest_table

convert(100, "USD", "EUR", bank="ecb")
# {'amount': 100, 'result': 85.38, 'rate': 0.8538, 'method': 'inverse', 'bank': 'ecb', 'date': '2026-09-02', ...}

latest_table("fed")["rates"]
```

## Live mid-market rates

Official tables are daily fixings. For real-time rates across 160+ currencies, [get a free API key](https://allratestoday.com/register) and:

```sh
export ALLRATES_API_KEY=your_key
currency convert 100 USD EUR --live
```

## Data files instead of an API

The same tables, with full history as CSV, live in [central-bank-exchange-rates](https://github.com/AllRates-Today/central-bank-exchange-rates) and can be fetched directly from `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/...`.

## License

MIT (this code). Rates from the keyless AllRatesToday API are free to use with visible attribution to [AllRatesToday](https://allratestoday.com). The open dataset in the [central-bank-exchange-rates](https://github.com/AllRates-Today/central-bank-exchange-rates) repo is licensed separately under CC BY-NC 4.0 (non-commercial).

## 🔗 Links

- **AI agents:** Claude Code plugin `/plugin marketplace add AllRates-Today/claude-code-plugin` · hosted MCP endpoint `https://allratestoday.com/api/mcp` (keyless)
- **New in Oct 2026:** agents can self-issue a trial key — `POST https://allratestoday.com/api/agent/keys` (JSON) → 100 calls / 7 days — and read the keyless [Daily Reference Rate](https://allratestoday.com/reference-rate/) (16:00 London fix) at `https://allratestoday.com/api/open/reference-rate`
- **API Documentation:** [allratestoday.com/developers](https://allratestoday.com/developers)
- **Register (Free):** [allratestoday.com/register](https://allratestoday.com/register)
- **Dashboard:** [allratestoday.com/profile](https://allratestoday.com/profile)
- **Status:** [allratestoday.com/status](https://allratestoday.com/status)
- **Postman:** [allratestoday.com/postman](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- **GitHub:** [github.com/AllRates-Today/python-currency-cli](https://github.com/AllRates-Today/python-currency-cli)

<sub>AllRatesToday is a trading name of ALLRATESTODAY LIMITED, registered in England and Wales, company number 17660007.</sub>
