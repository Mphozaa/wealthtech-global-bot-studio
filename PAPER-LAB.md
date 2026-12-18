# Paper lab · What triggers a bot?

[Open WealthTech Global](https://wealthtechglobal.pages.dev/) · [View the example JSON](paper-lab.json) · [Back to the guide](README.md)

**Goal** — Trace one simulated contract from its entry rule to its exit. You can do this signed out. Use **Paper test** throughout.

**Prefer to start without importing a file?** [Follow the one-page quick start](Quick-start.pdf) using the starter bot already in the studio.

## 1. Load the exercise

1. Open [paper-lab.json](paper-lab.json) on GitHub and choose **Download raw file**. Save it with the `.json` extension.
2. Open the [studio](https://wealthtechglobal.pages.dev/). If you have an unsaved bot, save it first. Choose the folder icon **Open saved bot**, then **Import WealthTech JSON**. On small screens, look under **Tools**.
3. Choose the downloaded file. Check for **Paper lab - One tick condition** and **Paper test** at the top. Importing settings does not start a run.

No download needed if you prefer to set up the same exercise by hand. Choose [FREE BOTS → Build your bot](https://wealthtechglobal.pages.dev/#free-bots) and enter the settings below. The screenshots illustrate the controls. Your selected values may differ.

## 2. Read the blocks

| Setting | Example | What to watch |
| --- | --- | --- |
| Market | Volatility 100 Index | The studio displays each new price as a tick. |
| Before purchase | Tick direction → rising | A higher price than the previous tick triggers the simulated entry. |
| Contract | Digit Over, prediction 5 | The final digit of the exit price must be 6, 7, 8 or 9 for the simulation to win. |
| Duration | 5 ticks | The exit depends on five ticks, regardless of chart interval. |
| Limits | Virtual stake $1, stop loss $1, take profit $1 | These are exercise settings. No cash is used in Paper test. |
| After purchase | Max. contracts 1, max. consecutive losses 1 | The simulation stops after one result. |

A rising tick tells the bot **when to enter**. It says nothing about the last digit five ticks later. For example, an exit price of `400.72` ends in 2, so this condition loses even if the price moved up.

<p align="center">
  <img src="settings.jpg" width="40%" alt="Quick settings showing trade definitions, the Add condition control and risk limits">
  &nbsp;
  <img src="indicators.jpg" width="53%" alt="Market analysis showing the Chart and Rule actions for indicators">
</p>

## 3. Run once and inspect the evidence

Keep **Paper test** selected and press **Start**. When the run finishes, open **Summary**. Check that **Contracts** shows one. In **Transactions**, inspect the result. In **Journal**, look for the entry and the stop message.

The simulator assumes an 80% profit on a win or loss of the entire stake. A $1 simulated contract therefore shows either +$0.80 or −$1.00. Deriv quotes can differ. One result cannot tell you whether a rule is profitable.

## 4. Make it your own

In **Quick settings**, change **rising** to **falling**, select **Apply settings** and run another paper test. Compare the waits for entry. Each test sees a different stream of prices, so the difference alone does not prove one rule is better.

To explore an indicator, open **Indicators**. Choose **+ Chart** to display it or **+ Rule** to use it in the entry logic. Review **Match all** and **Match any** before you test a second condition.

Choose **Save bot → Save on device** to keep your work in this browser. **Export JSON** creates a portable file with your settings. Keep personal information out of filenames and strategy names. Never post credentials, account numbers or login codes in public issues.

**18+** · Educational simulation only. Real trading can lose the entire stake. A 1% markup reduces potential payouts on eligible live contracts. WealthTech may receive affiliate commission on qualifying referrals.

[Return to FREE BOTS →](https://wealthtechglobal.pages.dev/#free-bots)