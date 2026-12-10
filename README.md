# IdleFarming

A small farming and trading game that runs in the terminal, written in C++20. I made it on the side to practise game logic, classes and a menu-driven game loop outside a game engine.

## How it plays

You start with 100 coins. From the main menu you can:

1. **Farm**: buy and plant seeds, check how your crops are growing, then harvest them.
2. **Check your inventory**: see what you've harvested.
3. **Visit the market**: the menu is in place; selling is the next thing to build.

## Build and run

You need CMake 3.14 or newer and a C++20 compiler.

```sh
cmake -S . -B build
cmake --build build
./build/IdleFarming
```

## Code layout

| File | What it does |
|---|---|
| `main.cpp` | Starts the game loop |
| `Game.*` | Money, inventory, main menu and input handling |
| `FarmingMode.*` | Planting, crop growth and harvesting |
| `MarketMode.*` | Market menu (selling still to do) |
| `Assets.*` | Shared game data |

It's a work in progress.
