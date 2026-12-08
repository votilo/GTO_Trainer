# GTO Preflop Trainer

A poker study tool for 6-max, 100bb cash games, contained in a single HTML file. It has no dependencies and no build step, and it works offline.

**Live app:** enable GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main` / root). The app is then served at `https://<your-username>.github.io/<repo-name>/`.

## Tabs

- **Trainer:** drills random preflop spots (opens from UTG/HJ/CO/BTN/SB, BB vs BTN/CO/UTG, SB vs BTN, BTN vs CO). Each answer is graded against mixed strategy frequencies, and stats are saved in the browser.
- **Play hands:** plays full hands from preflop to river against a simple bot. A coach shows pot odds, required equity, your equity against the opponent's estimated range, SPR and implied odds.
- **Ranges:** colour-coded 13×13 charts with raise/call/fold frequencies for every hand.
- **Equity:** a Monte Carlo calculator for a hand against a hand or a range, on any board.
- **Odds & Math:** calculators for pot odds, MDF, bluff break-even, implied odds and outs, plus bet-size cheat sheets and a quiz.

## Notes

The charts are simplified approximations of solver strategies, not exported solver data. After the flop the opponent is a simple equity-based bot, so postflop grades are pot-odds checks rather than GTO verdicts.

## Run locally

Open `index.html` in any modern browser.
