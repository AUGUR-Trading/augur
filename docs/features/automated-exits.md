# Automated exits

Every position can sell itself. Exits are checked **every second** and sold on the fast path.

## Exit types

| Exit | What it does | Example |
|---|---|---|
| **Take-profit** | Sells when the position is up by your target | TP +50% sells at 1.5× |
| **Stop-loss** | Sells when the position is down by your limit | SL −35% sells at 0.65× |
| **Tiered take-profit** | Sells part of the position at each level | 30% at +50%, 30% at +100%, rest at +200% |
| **Trailing stop** | Arms once the position is up by a set amount, then sells if it drops back by your distance from the high | Trail 50:25 arms at +50%, then sells on a 25% drop from the peak |

## Where exits come from

| How you bought | Exits used |
|---|---|
| Instant buy | Your Buy settings, or what you set on that buy |
| Channel or X sniper | That sniper's own exits |
| Calls auto-buy | Your Calls exits |
| Copy trading | The exits you set for that copied wallet |
| Snipe Top Picks | The exits set for Top Picks |

## Changing exits later

Change take-profit, stop-loss or tiers on any open position, at any time, from **Manage**. **The exits you set last are the ones that apply.** After buying more of the same token, open **Manage** and check the exits are still what you want.

## Trailing stops on open positions

Any open position (a snipe, an Instant Buy, a copy trade or a token you imported) can get a trailing stop after it was bought, or have it changed or turned off.
- **App:** Home → tap the position's exits line (the TP / SL / Trail chips) → **Trailing stop**. Presets Off, +30/−15, +50/−25, +100/−30, or your own two numbers.
- **Telegram bot:** /positions → tap the position → **〽️ Trailing stop**.

A trail set or changed on an open position **starts fresh from that moment**: it tracks its own high from then on, never an older peak, so setting it never sells you on the spot.

Position cards show the exits on every row. A purple **Trail ≤ +X%** chip means the trail is armed and would sell if P&L falls to +X%. An amber **TP first** chip means the take-profit sits at or below where the trail arms, so the TP sells first. To let a runner ride, set TP to **Off** and keep a stop-loss.

There are **no hidden defaults**: a position uses exactly the exits set when it was bought. If none were set, it shows "off".

## What an exit can't promise

An exit triggers at your number, then sells at the **next available price**. In a sudden crash, or in a pool with little liquidity, the fill can be well past your stop. In the first minutes of a launch, gaps of 10–30% between candles happen. Size for that.

## Panic sell

**Panic** on Home sells every open position across every wallet at once. Use it when you need out of everything.

## Wake exits

Whale copies work differently: they close when the whale exits or your stop-loss is hit. See [Wake](wake.md#closing).
