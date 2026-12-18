[![WealthTech Global Bot Studio. Build a trading bot with blocks and test it on live Deriv prices.](welcome.png)](https://wealthtechglobal.pages.dev/)

# WealthTech Global · Free bot builder for Deriv

[**Browse FREE BOTS →**](https://wealthtechglobal.pages.dev/#free-bots)  ·  [**Open the builder →**](https://wealthtechglobal.pages.dev/)  ·  [**One-page quick start (PDF)**](Quick-start.pdf)  ·  [Guided example](PAPER-LAB.md)

Start with one of **353 free demo templates** or build your own bot with blocks. Watch it respond to live Deriv prices and inspect each decision in the journal. **Paper testing requires no account or deposit.**

**18+** · WealthTech is an independent platform. You can lose the entire stake on a live contract. A [1% markup](https://developers.deriv.com/docs/intro/markup/) reduces the potential payout on eligible live trades. WealthTech may also earn affiliate commission from qualifying referrals.

[![WealthTech’s signed-out bot builder with a tick direction condition and a one-contract limit in Paper test mode](builder.jpg)](https://wealthtechglobal.pages.dev/)

## Try your first bot without writing code

1. Open the [bot builder](https://wealthtechglobal.pages.dev/). Keep **Paper test** selected.
2. In **Quick settings**, set **Max. contracts** to **1**. Under **Before purchase**, add or edit one condition. For example, set **Tick direction** to **rising**. Select **Apply settings**.
3. Press **Start**. When the condition matches, the simulator follows the next ticks. Open **Summary → Journal** to see when it entered and why it stopped.
4. Change just one thing, such as **rising** to **falling**, and try again. What changed about the wait for entry?

Prefer a ready-made exercise? [Load the practice file and follow the walkthrough](PAPER-LAB.md). You can save your own settings on your device or export them as JSON.

## Explore 3,361 entries in the free bot library

[![Free bot library with search, contract filters, Load template, Replay and Build your bot](library.jpg)](https://wealthtechglobal.pages.dev/#free-bots)

Open [**FREE BOTS**](https://wealthtechglobal.pages.dev/#free-bots) and change **All files** to the type of exercise you want.

| Filter | Entries | What you can do |
| --- | ---: | --- |
| Demo templates | 353 | Load a market and direction. Supply your own entry rules and limits. |
| Tick replay | 935 | Simulate supported strategy blocks on recent price ticks. |
| Stake tests | 1,497 | See how hypothetical wins and losses affect the stake. |
| Review only | 857 | Check why a file cannot run in the studio. |

The filters overlap. One file can have both a template and a replay. The counts include variants and files for review. Only the rules you configure in the builder can run as orders. The original strategy files stay on the server.

## See what the bot is reading

Select **Chart** to switch between ticks and 1, 5 or 15-minute candles. In **Indicators**, choose from 28 studies and levels. **+ Chart** displays a study. **+ Rule** adds a condition to the bot. Adding a line to a chart alone does not change your entry rules.

[![Volatility 100 Index chart in Paper test mode with one-minute candles, EMA 20 and RSI 14](chart.jpg)](https://wealthtechglobal.pages.dev/)

## Know which mode you are using

- **Paper test** uses incoming Deriv prices. **Tick replay** uses recent prices. The builder simulates an 80% profit on a win and a full stake loss otherwise. These assumptions can differ from actual quotes.
- **Deriv demo** uses virtual funds in a connected Deriv account. Keep your password and verification codes on Deriv’s sign-in page.
- **Deriv live** uses real money where available. The studio requires separate confirmation for each quote. Review the cost, maximum loss and potential payout before deciding. Closing the browser does not cancel a purchased contract.

Simulations cannot predict future results. The examples teach the controls and offer no trading recommendation. Availability depends on location and eligibility. [Read the fee, privacy and risk disclosure](https://wealthtech-academy.wealthtechglobal.chatgpt.site/#disclosure).

---

**What’s in this repository?** A visual guide, a paper-test exercise and screenshots. The studio runs at [wealthtechglobal.pages.dev](https://wealthtechglobal.pages.dev/). The library draws on the ORSTAC collection by Alan Victor ([MIT notice](https://wealthtechglobal.pages.dev/orstac-license.txt)). Deriv provides market data and trading services.

[**Open the free library →**](https://wealthtechglobal.pages.dev/#free-bots)