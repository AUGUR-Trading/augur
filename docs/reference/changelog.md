# Changelog

Notable releases, newest first.

## December 2026

- **Wake Auto** (12 Dec, early access): a second Wake mode with no whale needed. Wake scans the top 1,000 Meteora pools every 10 minutes, picks the steadiest well-paid SOL pool, places a buy range under the price and exits at your take profit, stop loss or time limit. Live picks, range view, TP/SL meter and countdown in the app. [Docs](../features/wake.md#auto-mode)
- **Wake range view** (12 Dec): every open Wake position shows its range with a "now" marker, how much is SOL vs token, and live token stats with a Chart button.
- **Wake** (12 Dec): whale copy has a new name. Same feature, same settings, same copies. [Docs](../features/wake.md)
- **Faster Wake copies + fees shown** (10 Dec): most copies land 2-6 seconds after the whale; each copy shows LP fees earned, SOL vs token and the rent you get back.
- **Wake redesign** (9 Dec): podium of the top whales, ranked rows with one-tap Copy, setup progress, and "Who you're copying" with each whale's record next to *your* result.
- **PancakeSwap Infinity routes** (9 Dec): BNB Chain coins that only trade in hooked Infinity pools now buy, sell and snipe directly.
- **Fast send** (6 Dec): every Solana buy and sell also goes out through a faster lane into the block. Optional **Max send** for contested launches. [Pricing](../features/pricing-and-fees.md)
- **EVM sniping in the Telegram bot** (6 Dec): pick exactly which chains each sniper buys on, sized in each chain's own coin, plus a ❓ Help button on every bot screen.
- **Import your own EVM wallet** (5 Dec): one 0x key or recovery phrase works across every EVM chain. TP/SL now use exactly what you set, with no hidden defaults.
- **Trailing stops on open positions** (5 Dec): add, change or remove a trailing stop after you buy, in the app and the bot. New position cards show TP, SL and Trail on every row. [Docs](../features/automated-exits.md)
- **Top Picks skips farmer devs** (5 Dec): no calls on devs who launched 3+ coins in a week with none graduating. Picks also post to the [announcements channel](https://t.me/AUGURtrading).
- **Oracle Drift v2** (5 Dec): real drift physics, e-brake, tyre smoke, light trails and a new engine sound.
- **Meta Radar** (3 Dec): the hottest metas right now, with copycat coins flagged against the originals.
- **Elysium** (3 Dec): a fourteenth EVM chain.
- **Quantum-safe keys + signed P&L cards** (3 Dec): imported keys travel over ML-KEM links; P&L cards carry a post-quantum signature.
- **Oracle Run GT** (1 Dec): the game rebuilt as an open neon city.

## November 2026

- **A.U.G.U.R Pro** (17 Nov): a desktop trading terminal at [augur-trade.com/pro](https://augur-trade.com/pro). [Showcase](https://github.com/AUGUR-Trading/pro)
- **Browser extension** (17 Nov): a one-click buy eye on DexScreener, pump.fun, Birdeye, GMGN, Photon, Solscan and X, plus the Tab Sniper.
- **Use your own wallet** (17 Nov): import a private key in Pro, the app or the Telegram bot.
- **Search groups we follow** (17 Nov): add a sniper group by searching the groups and channels the sniper already reads.
- **Bundle forensics** (20 Nov): the rug guard names who ran a launch.
- **Serial devs with traction pass** (23 Nov): devs with real graduations or runners are no longer blocked as serial launchers.
- **Moonshot** (23 Nov): an all-in launch game with a 5x target and a trailing Goldline stop.

## October 2026

- **Snipers switch off on an empty wallet** (20 Oct): two calls in a row without the SOL to buy and your snipers pause, with a message to top up. [Docs](../features/channel-sniper.md#speed-and-safety)
- **Faster channel sniper** (20 Oct): calls are picked up about a second after they're posted, and the buy lands about half a second later.
- **Official group** (19 Oct): [t.me/AUGUR_Trade](https://t.me/AUGUR_Trade), hosted by A.L.F. Launch news lands there first.
- **No double buys** (18 Oct): a timed-out fast route is checked against your wallet before any other route buys. [Docs](../features/channel-sniper.md#speed-and-safety)
- **MAD → A.U.G.U.R 1:1** (17 Oct): $MAD holders carry over 1:1 through [augur-trade.com/collect](https://augur-trade.com/collect) until 24 Oct, 08:23 UTC.
- **Liquidity on every launchpad** (17 Oct): risk scans read a bonding curve's real liquidity from the chain for any launchpad, not just pump.fun, and pick the curve over tiny side pools. [Docs](../features/risk-scan.md)
- **Invite links on augur-trade.com** (17 Oct): invite links, QR codes, share text and invite passes all point to the A.U.G.U.R invite page. [Docs](../features/referrals.md)
- **Whale copy** (17 Oct, renamed **Wake** on 12 Dec): copy Meteora DLMM liquidity whales from your bot wallet.
  - Discover views: *Earning now*, *All*, *A.U.G.U.R* (our own engine's whales and finds) and *New finds*.
  - Ranked by measured copy results, never by the whale's own profit.
  - Whale books show SOL pairs only, split into SOL net and tokens out.
  - A share of profit on winning copies only, nothing on losses (2% since 18 Oct).
  - [Docs](../features/wake.md)
- **A.U.G.U.R** (16 Oct): new name, new look, new site at [augur-trade.com](https://augur-trade.com), self-hosted fonts and a simpler buy flow.
- **Live prices everywhere** (15 Oct): charts, cards and positions all marked to the same live price.
- **Snipe Top Picks** (13 Oct): auto-buy coins the pick model scores 90+. Top Picks rebuilt on a trained model.
- **Widgets** (11 Oct): P&L, positions and whale stats on your Android home screen or as a floating overlay.
- **Auspice v3** (10 Oct): ten engines and a dump-probability model. [AUGUR-Trading/auspice](https://github.com/AUGUR-Trading/auspice)
- **Rug guard for snipers** (9 Oct): serial developers, concentrated supply and bundled launches are skipped before buying.
- **Complete trade history** (9 Oct): Recent trades now includes on-chain swaps made outside the app.
- **Token age** on every coin (9 Oct).
- **Crews and profiles** (3–6 Oct): crew chats, call tracking and public profiles.
- **Multichain** (4 Oct): 14 EVM chains and a bridge between any of them and Solana.
- **Non-SOL pairs** (5 Oct): tokens that trade against other coins route through a swap aggregator automatically.
- **Connect wallet** (2 Oct): browse read-only with your Phantom or Solflare balances.
- **Referrals** (1 Oct): up to 25% of invitees' fees, plus 10% cashback for invitees.
- **Scan guard on Calls** (1 Oct): every call scanned, with safety rings and filters to skip Avoid tokens.

## September 2026

- **Send any token** (29 Sep), signed on your device.
- **Copy Trader rebuilt** (29 Sep): grades from copy-backtests, a Discover tab and exit presets.
- **Instant buy, simplified** (29 Sep): one screen, from paste to buy.
- **Holder rewards** (24 Sep): half of all fees to holders, paid daily in SOL.
- **Multi-wallet** (22 Sep): Main plus up to 8 wallets, a Buy-from picker, move SOL between wallets and collect into Main.
- **Calls filters** (21 Sep): pump.fun-only, liquidity, age, transaction and social rules, plus presets.
- **Sells verified on chain** (15 Sep): the app only says "Sold" when the tokens actually left your wallet.
