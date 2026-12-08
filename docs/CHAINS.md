# Supported chains

| Chain | Status | Deposit | Notes |
|---|---|---|---|
| **Robinhood Chain** | Live | ETH, USDG | Trades route through an aggregator, including tokens still on PONS's launchpad. |
| **Solana** | Live | SOL, USDC, USDT | Includes pump.fun and Bags launchpad tokens before they graduate, if you turn that on. |
| **Elysium** | Live | HYPE, USDC | Money moves in and out through HyperEVM. |
| **BNB Chain** | Coming soon | BNB, USDC | Built; switched on after launch. |
| **Avalanche** | Coming soon | AVAX, USDC | Built; switched on after the other chains. |
| **Base** | Coming soon | ETH, USDC | Built; switched on after launch. |
| **Ethereum** | Coming soon | ETH, USDC | Built; switched on after launch. |
| **Polymarket** (Polygon) | Live | USDC from several chains, converted to pUSD | Copies bets from Polymarket bettors. See below. |
| **Hyperliquid** (perps) | Live | Dollars from any Copybara balance, or USDC on Arbitrum | Copies perps traders, or inverse trades them. Bronze tier and up. See below. |

## On every chain

- **One wallet per chain family.** Your EVM address is the same on every EVM chain. Solana has its own address.
- **Network fees.** Trades need a little of the chain's own coin (ETH, SOL, HYPE) for fees. A USDC or USDG deposit brings about $0.50 of it, and Copybara warns you when it runs low.
- **Moving money.** The Wallets page shows every balance you have (token trading, Polymarket and perps) and moves money between them and between chains. A copy can also bring funds to its chain when you set it up.
- **Any wallet can be copied,** including wallets trading through terminals. Exchange and app accounts shared by many people, and addresses far busier than one trader, are refused, because they aren't one person's trades.

## Limits

- **Speed depends on the chain.** A copy follows within seconds, but no copy can land in the same block as the trade it copies.
- **Thin markets.** In tokens with little liquidity, a copy can get a different price from the wallet it copies. The price-movement check skips a trade when the gap is too large.
- **Odd transactions.** Transactions too tangled to read safely aren't copied.

## Polymarket

- **Where it works.** Polymarket doesn't accept new bets from some countries. Copybara checks your location before copying bets for you. Where only closing is allowed, your open bets can still be sold.
- **Your Polymarket wallet.** Bets are placed from your own Polymarket wallet, which your Copybara wallet controls. Polymarket's relayer pays the Polygon network fees.
- **Deposit** from your Copybara wallet, or send USDC from another chain.
- **Winnings** from bets held to the result are claimed into your Polymarket balance automatically.
- **Withdraw** from the Wallets page, back to your token trading wallet.

## Hyperliquid

- **Where it works.** Hyperliquid doesn't allow trading from some countries and regions. Copybara checks your location before turning real money on, and again before each new position. Where it isn't allowed, open positions can still be closed.
- **Your Hyperliquid account** is your Copybara EVM wallet. Every position uses isolated margin.
- **Deposit** from any of your Copybara balances (bridged straight into the account, from $10), or send USDC on Arbitrum to your account address.
- **Withdraw** as USDC on Arbitrum, to your token trading wallet or an address you choose, signed by your own wallet in the browser. Hyperliquid keeps $1 of each withdrawal.
- **Paper first.** Copies run on a $1,000 paper balance at real prices until you turn on real money. The paper balance never resets.
