# Asteroids Game

A classic Asteroids arcade game remake built with Python and Pygame.

<img width="1289" height="753" alt="image" src="https://github.com/user-attachments/assets/d42f0460-9cdb-4b84-ace5-e835f023468e" />

## Description

Navigate your spaceship through an asteroid field, shooting asteroids to survive and rack up points. Asteroids split into smaller pieces when hit, creating an increasingly challenging gameplay experience.

## Features

- Classic asteroids gameplay mechanics
- Progressive difficulty as asteroids split
- Score tracking
- Smooth controls and physics
- Continuous asteroid spawning

## Controls

- **W** - Move forward
- **S** - Move backward
- **A** - Rotate left
- **D** - Rotate right
- **SPACE** - Shoot

## Installation

1. Clone the repository:

```bash
git clone <your-repo-url>
cd pygame-asteroid
```

2. Create a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install pygame
```

Or if using uv:

```bash
uv sync
```

## Running the Game

```bash
python main.py
```

## Requirements

- Python 3.12+
- Pygame 2.6.1

## How to Play

- Avoid colliding with asteroids - one hit and it's game over!
- Shoot asteroids to break them into smaller pieces
- Smaller asteroids are worth the same points but harder to hit
- See how high you can score!

## Project Structure

- `main.py` - Game loop and main logic
- `player.py` - Player spaceship class
- `asteroid.py` - Asteroid class and splitting behavior
- `shot.py` - Bullet/projectile class
- `circleshape.py` - Base class for circular game objects
- `asteroidfield.py` - Asteroid spawning system
- `constants.py` - Game configuration and constants

## Credits

The base of this project was built following the [Build Asteroids with Python](https://www.boot.dev/courses/build-asteroids-python) course from [Boot.dev](https://www.boot.dev/). Scoring system was additionally added.

## License

This project is open source and available for educational purposes.

