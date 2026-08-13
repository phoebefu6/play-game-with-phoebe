<!-- phoebe header -->

[![Open the live hub](https://img.shields.io/badge/%E2%96%B6%20open%20the%20live%20hub-1f6feb?style=for-the-badge)](https://phoebefu6.github.io/play-game-with-phoebe/)
[![Star this repo](https://img.shields.io/github/stars/phoebefu6/play-game-with-phoebe?style=for-the-badge&label=star%20this%20repo&color=444444)](https://github.com/phoebefu6/play-game-with-phoebe/stargazers)

### ▶︎ [Open the live hub →](https://phoebefu6.github.io/play-game-with-phoebe/)

Free and open. Every build links to its source.

<!-- /phoebe header -->
# Play Game With Phoebe

A small, growing arcade of browser games made with Codex.

## Homepage

Play the live arcade here: [https://phoebefu6.github.io/play-game-with-phoebe/](https://phoebefu6.github.io/play-game-with-phoebe/)

## Games

| Game | Status | Controls | Play |
| --- | --- | --- | --- |
| Table Tennis | Playable | Arrow keys move the paddle, Space serves or pauses | [Live game](https://phoebefu6.github.io/play-game-with-phoebe/games/table-tennis/) |
| Billionaire Blowout | Playable | Tap/click to buy, type to search the catalog | [Live game](https://phoebefu6.github.io/play-game-with-phoebe/games/billionaire-blowout/) |

## Repository Layout

```text
play-game-with-phoebe/
├── assets/
│   └── ai-background.png
├── games/
│   ├── billionaire-blowout/
│   │   ├── DATA.md
│   │   ├── DESIGN.md
│   │   ├── MIDJOURNEY-PROMPTS.md
│   │   ├── icons/
│   │   └── index.html
│   └── table-tennis/
│       └── index.html
├── index.html
└── README.md
```

## Adding Future Games

1. Create a new folder under `games/`, such as `games/snake/`.
2. Put the game entry point in that folder as `index.html`.
3. Add any shared images or audio to `assets/`.
4. Add the new game to the table above.
5. Optional: give a game its own `icons/` folder for AI-generated art, but keep an emoji or inline-SVG fallback in the code so the game still works if an image is missing (see `games/billionaire-blowout/`).

The goal is to keep every game easy to open, easy to share, and organized enough that this repo can grow without turning messy.
