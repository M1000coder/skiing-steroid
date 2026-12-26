# 🎿 Skiing Steroid

**Ski length, wax and lift value for powder days.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for skiers and snowboarders who want the number now, not another account.

![Skiing Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/skiing-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Ski length guide** (cm)
- **DIN estimate** (DIN)
- **Wax temperature margin** (°C)
- **Lift pass value** (€/day)
- **Vertical per day** (m)
- **Calories ski day** (kcal)
- **Boot fit shell gap** (mm)
- **Avalanche slope angle** (degrees)
- **Gear cost per day** (€/day)
- **Drive to resort** (€)
- **Snowfall fresh depth** (cm)
- **Layer warmth score** (score)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
