# Asteroids Game

![Screenshot af spillet](assets/images/ingame-image-asteroid-game.png)

A 2D space shooter built in Python with [pygame](https://www.pygame.org/). Fly your ship, dodge incoming asteroids, and shoot them into smaller pieces.

<br>

## Prerequisites

- **Python 3.13+**
- **[uv](https://docs.astral.sh/uv/)**, the Python package and project manager
- A Unix-like shell (e.g. `bash` or `zsh`)

<br>

## Getting Started

Clone the repository and start the game:

```bash
git clone https://github.com/Hejsel/asteroids-game.git
cd asteroids-game
uv run main.py
```

> [!NOTE]
> `uv` installs the dependencies (`pygame`) automatically the first time you run the game.

<br>

## Gameplay Controls

| Key     | Action        |
| ------- | ------------- |
| `W`     | Move forward  |
| `S`     | Move backward |
| `A`     | Rotate left   |
| `D`     | Rotate right  |
| `Space` | Shoot         |

<br>

## Project Structure

```
.
├── main.py           # Entry point and game loop
├── player.py         # Player ship: movement and shooting
├── asteroid.py       # Asteroid behavior and splitting
├── asteroidfield.py  # Spawns asteroids over time
├── shot.py           # Projectiles fired by the player
├── circleshape.py    # Base class for circular game objects
├── constants.py      # Game settings (screen size, speeds, etc.)
└── logger.py         # Logs game state and events
```

<br>

## Configuration

Settings such as screen size, player speed and shooting cooldown live in `constants.py`. Change the values there to adjust the game.

<br>

## Learning Goals

The learning goals of this project are as follows:

- To introduce myself to multi-file Python projects
- To get used to referencing documentation
- To try a real-world use case for object-oriented programming
- To have a ton of fun building a rewarding project!
