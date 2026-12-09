| Term | Definition | Use When | Avoid |
| --- | --- | --- | --- |
| F1 event | A provider session represented as an individual betting event in the application. | Referring to the unit listed, bet on, and settled. | Treating an entire race weekend as one event or assuming events are race sessions only. |
| Driver market | The participating drivers offered for an event, with each driver's full name, ID number, and win odds. | Describing the betting selections returned with an event. | Confusing offered selections with submitted bets or finishing positions. |
| Odds quote | A server-identified offer binding an event and driver to random integer odds of 2, 3, or 4 for five minutes. | Describing the price accepted when placing a bet. | Trusting client-supplied odds or repricing an accepted bet. |
| Single bet | A EUR stake placed by one user on one driver winning one event at accepted quoted odds. | Describing the supported wager. | Accumulators, multi-selection wagers, or interpreting single as one bet per user/event. |
| Settlement | Atomic recording of an event's outcome, resolution of its pending bets, and crediting of winning payouts. | Describing the final outcome-processing operation. | Generating a random winner, paying twice, or correcting a recorded winner. |
| Payout | The amount credited for a winning bet, equal to its stake multiplied by its accepted odds and including the original stake. | Describing the winning balance credit. | Treating payout as net profit or returning the stake a second time. |
