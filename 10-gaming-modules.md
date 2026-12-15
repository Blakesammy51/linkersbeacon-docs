# Gaming modules

All games use $ITL (tITL on the testnet), run through smart contracts on InterLink Chain, and settle automatically. Stakes come from fixed tiers like 0.01, 0.05, 0.1, 0.5, 1 and 5 $ITL. The tiers can change.

| Game      | The user predicts                               | Status      |
| --------- | ----------------------------------------------- | ----------- |
| Dice      | Higher, Equal or Lower than the system roll     | Live        |
| Coin Flip | Heads or Tails                                  | Live        |
| Plinko    | Where a ball lands on a multiplier grid         | Coming soon |
| Rock      | Simple prediction game; rules not yet published | Coming soon |
| Limbo     | Chooses a target multiplier before playing      | Coming soon |

{% hint style="info" %}
Fees. The protocol takes a 5% house fee on every wager — win or loss — collected before the round settles. Winnings are paid in $ITL (or $ITLG). Playing also earns Beacon XP, which is tracked off-chain and is not an on-chain token. Odds: games carry a built-in house edge on top of the fee — coin flip wins about 45% of the time, and dice are weighted against the chosen Higher/Lower side (Equal pays 3.96×). These odds are fixed in the contract.
{% endhint %}

## How a game round works (Dice and Coin Flip)

1. The user picks a prediction.
2. The user picks a stake tier.
3. The user approves the transaction in the wallet.
4. The contract generates the result and pays winners automatically.
5. The result is recorded on-chain.
