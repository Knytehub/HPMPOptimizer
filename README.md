# HP / MP Optimizer

Single-file calculator for the minimum-EXP path to a target HP and MP.

**Live page:** open `index.html` in any browser, or host on GitHub Pages at
`https://knytehub.github.io/HPMPOptimizer/` once Pages is enabled in repo settings.

## What it does

Given current stats, target HP/MP, and free stat points, the optimizer searches
all valid allocations and returns the plan with the lowest total EXP cost.

It accounts for:

- Direct HP buys (+50 HP at cost `500 · HP`)
- Direct MP buys (+25 MP at cost `500 · MP + 12,500`)
- Stat purchases (+1 stat at cost `2,000,000 + 75,000 · level`)
- Free stat points that must be spent before EXP-bought stats
- Stat conversions: STR +25 HP, CON +50 HP, INT +20 MP, WIS +40 MP per point

## Strategy the optimizer applies

- **Free → CON first.** Free CON saves the most expensive HP buy on the curve.
- **Direct buys before stat buys.** Direct cost grows with current HP/MP, so
  paying while low is much cheaper than paying after stats inflate it.
- **CON vs direct HP crossover.** Direct is cheaper while
  `HP < 4,000 + 150 · CON`. Most builds stay below.
- **WIS dominates INT 2:1.** Same EXP cost, double the MP per point.
- **STR is never optimal.** Same cost as CON, half the HP.

## Usage

Open `index.html`. Edit any field — the plan recomputes live. Use the preset
buttons to load example characters or clear all fields.

## License

MIT
