# Dota Build Advisor

![FastAPI](https://img.shields.io/badge/FastAPI-007E71?style=flat-square&logo=fastapi&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-A13D12?style=flat-square&logo=rust&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1767B8?style=flat-square&logo=docker&logoColor=white)

A web app for choosing a hero, planning a build and understanding how much match data supports a recommendation.

![Walkthrough of the draft, three ranked suggestions, a build and the matchup table](demo.gif)

## Reading a recommendation

In this example, the team already has Axe and Crystal Maiden. The opponent has Pudge and Sniper. With four heroes taken, the engine ranks 122 candidates from a historical pool of 126. Two options tie at 83, but their matchup, synergy and composition scores differ. A player can compare those trade-offs before choosing.

**83 is a ranking score on a 100-point scale.** It does not predict an 83% chance of winning. In this snapshot, pick-rate rank contributes 60% of the score. That makes popular heroes a strong baseline and can underrepresent specialists.

## Two data paths

```mermaid
flowchart LR
    UI[React draft builder] --> API[FastAPI]
    API --> R[Rust ranking service]
    R --> S[Versioned hero snapshot]
    API --> B[Build and matchup queries]
    B --> DB[(SQLite)]
    J[Stats imports] --> DB
```

The ranking snapshot and the build database update independently. The picker displays the historical patch and the number of eligible heroes. Build details show sample counts and import dates. Manual picks remain usable when the ranking service is offline.

## Why sample size matters

A 70% win rate from ten matches is much less convincing than the same rate from thousands. The matchup view reports the raw rate and match count, then shrinks the difference from the hero's average toward zero for smaller samples. This makes the ranking less sensitive to a handful of unusual games.

The demo uses a historical 7.41 snapshot. Current patch coverage can differ. The app is separate from my [open-source desktop draft assistant](https://github.com/Fedodor/Draft), which reads live game events.

*Public engineering note by [Fedor Sokolov](https://github.com/Fedodor). Application source is private. Dota 2 and its game assets belong to Valve.*
