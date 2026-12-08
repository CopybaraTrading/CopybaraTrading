# Changelog

What changed in Copybara, newest first. Small fixes are grouped together.

## 6 to 7 December 2026

- **Perps: moving a stop loss or take profit** shows what that price means for the trade, as a percentage and in dollars, before fees.
- **Positions first:** with positions or bets open, your Positions box is the first box on each section's page.
- **Token trading positions** are one Positions box with an Open / Closed switch, as on Perps.
- **Deposit and Withdraw** everywhere, in place of "Add money" and "Take money out".
- **Wallets:** one page with every place your money sits, and deposits, withdrawals and moves for each.
- **PnL cards** in the Elysium look, with Save image, Copy image and Post on X; a card pops up for every closed trade, including perps.
- **Fixes:**
  - a copy's stop loss is placed once, not again and again;
  - a perps copy's price limit follows your "skip if the price moved" setting;
  - turning real money on no longer fails with "Something went wrong";
  - moving money out of Elysium works again.
- **Fomo:** the Fomo tab stays, and says Coming soon.
- **Roadmap:** Shipped, Live now and Upcoming.

## 5 December 2026

- **Hyperliquid perps with real money are live,** for Bronze tier and up.

## 3 to 4 December 2026

- **Hyperliquid: real-money perps copying, built.** Turn on real money in your perps wallet: a location check, a one-time approval of Copybara's 0.1% builder fee signed by your own wallet, deposit from any Copybara balance or USDC on Arbitrum, withdraw as USDC on Arbitrum. Copies open real positions with isolated margin, your stop loss and take profit resting on Hyperliquid itself, and a liquidation watch. Every order is checked by the guard before signing; the bot can never sign a transfer or a withdrawal.
- **Risk warning:** what leverage and liquidation mean for a perps copy.
- **A shareable PnL card for every closed trade,** not just token sales.

## 1 December 2026

- **$BARA is live on Montra, on Elysium.** The contract address and launch proofs are on [copybara.trading/tokenomics](https://copybara.trading/tokenomics).
- **Open to everyone:** no beta code needed.

## 28 to 30 November 2026

- **Top wallets:** the best Robinhood Chain and Elysium traders, ranked every day by Copybara itself, with:
  - a "Real traders only" switch that hides bots;
  - paste any wallet or Pons profile to see its figures;
  - Copy this wallet, which opens the copy form filled in.
- **New look:** Elysium, ancient Greek marble and gold by day, navy and gold by night, with the new mascot.
- **$BARA holder rewards:** holders see the HYPE their wallets have earned.
- **Every box can be minimised,** remembered per page.
- **Move money** between your token trading, Polymarket and perps wallets.
- **Setup guides** for token trading, Polymarket and perps.
- **Sign-in on phones** through WalletConnect, for wallets other than MetaMask and Phantom.

## 25 to 27 November 2026

- **Hyperliquid perps:** the best and worst traders ranked every day, and copying them on paper (copy or inverse trade), with stop loss, take profit and a high-leverage warning.
- **Join positions** a trader adds to (on by default, marked Joined).
- **All positions:** token, Polymarket and perps positions on one page.
- **Name copied wallets,** shown everywhere they appear.
- **Polymarket: winning bets are claimed** into your Polymarket balance automatically.
- **Chat:** message the team from the site; replies come by email.

## 23 November 2026

- **Polymarket:**
  - Holder tier: one bettor, basic options, up to $25 a bet; Bronze tier and up: as many bettors as copied wallets;
  - selling a bet asks first, with the price and what it returns;
  - activity shows the price they paid, the price when Copybara checked, and how many seconds after their bet;
  - the page shows wallet balance, open bets, profit and loss and copy slots along the top.

## 22 November 2026

- **Status page:** [copybara.trading/status](https://copybara.trading/status) shows whether each part of Copybara is working, and any incidents.
- **Polymarket: real-money bet copying.** Bets are placed from the bets service and checked by the guard before signing. Paper copies stop once betting opens.
- **Polymarket: faster copies.** Bettors' bets are spotted on Polygon within seconds, not from Polymarket's trade list.
- **Polymarket: deposit** from your Copybara wallet, and see how much arrives before you move it.
- **Polymarket: markets past their listed end time** are copied while they are still open.
- **Top bettors:** a new column shows how many bets each bettor placed in the last 24 hours, 48 hours, 72 hours, week or 2 weeks.
- **Home page:** a new FAQ.

## 21 November 2026

- **Polymarket: top bettors** are ranked by win rate, return and profit, and you can look up any bettor.
- **Polymarket: copy a bettor's bets**, with your own settings for each bettor:
  - bet size and price range;
  - time until the market ends, and market liquidity;
  - categories, and their minimum bet;
  - selling with them or holding to the result;
  - take profit, stop loss and spending limits.

## 20 November 2026

- **Fixes:**
  - stop losses skipped for low gas now run;
  - a backup for Elysium;
  - a more accurate sell quote.
- **Security update** to the website framework.

## 18 to 19 November 2026

- **Sale messages and PnL cards:** a "Sale succeeded" message, and a shareable profit-and-loss card for each position.
- **Sales work when ETH runs low,** and a warning says when it has run out.
- **Add ETH from your own wallet,** and trades skipped for lack of gas say so.
- **Roadmap page** redesign.

## 16 November 2026

- **Fees:** a flat 0.5% on every bot trade, with no extra fee on profitable sales.
- **Positions:** a live sell quote before you sell.
- **Wallet:**
  - see what each chain holds, coin by coin;
  - swap a chain's dollars and its own coin with no Copybara fee.
- **Activity:** filter by everything, bought, sold or skipped.
- **Copy settings:** a "Copy repeat buys" switch, with a maximum per token.
- **Faster EVM sends:** confirmations are checked at block speed.
- **Home page FAQ and Roadmap page.**

## 14 to 15 November 2026

- **Faster copies:** live log subscriptions on EVM chains.
- **Robinhood Chain:** trades route through an aggregator, including PONS launches.
- **Solana launchpad tokens** (pump.fun, Bags) can be copied before they graduate. A switch on the Copy page controls this.
- **Copies:**
  - price movement is checked on the live quote;
  - app accounts and addresses too busy to be one trader are refused.
- **Deposits:** USDC and USDG deposits bring $0.50 of the chain's own coin for network fees.
- **Activity:** pages of 10, 20 or 50 trades, and each trade opens to show its details, including your price next to the copied wallet's.
- **Wallet:** a Bridge button moves money between chains at any time.
- **Sign-in:** with a wallet or email only. Copies are approved silently by your own Copybara wallet, with no passkey prompts.
- **Website:** a stricter Content Security Policy.

## 12 to 13 November 2026

- **Private beta launch:** copy trading on Robinhood Chain, Solana and Elysium.
- **Paper trading** for test accounts.
- **Public backup nodes** keep copies running if the main data provider fails.
