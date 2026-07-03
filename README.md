# Play Game With Phoebe

A small, growing arcade of browser games made with Codex.

## Games

| Game | Status | Controls | File |
| --- | --- | --- | --- |
| Table Tennis | Playable | Arrow keys move the paddle, Space serves or pauses | [games/table-tennis/index.html](games/table-tennis/index.html) |

## Repository Layout

```text
play-game-with-phoebe/
├── assets/
│   └── ai-background.png
├── games/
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

The goal is to keep every game easy to open, easy to share, and organized enough that this repo can grow without turning messy.
