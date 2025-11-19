# Creature Battle Project (OOP + Git Branching Practice)

This project is designed to help me learn **object-oriented programming** in Python — especially **inheritance** — while also practicing key **Git concepts** like branching, merging, conflict resolution, and version history.

I will begin with a base class (`Creature`) and create additional subclasses on separate Git branches to simulate a real development workflow.

---

## Learning Objectives

### Python / OOP

- Understand and implement **classes**
- Use **inheritance** to extend behaviors
- Override and extend methods (e.g., `attack()`)
- Practice writing simple test code in `main`

### Git / Version Control

- Create and switch branches
- Merge branches into `main`
- Resolve merge conflicts
- View commit history (`git log --graph --all`)

---

## Project Structure

```bash
oop_creature_code/
│
├── creature_simulation.py # Base class + subclasses
└── README.md # This file
```

## Project Structure

### Base Class: `Creature`

The foundation class that all specialized creatures inherit from.

### Core Attributes:

- `name`: Creature identifier
- `hp`: Health points (determines if creature is alive)
- `attack_power`: Base damage capability

### Key Methods:

- `attack(target)`: Basic attack mechanism
- `is_alive()`: Checks if HP > 0
- `__str__()`: String representation

## Specialized Creature Classes

### 1. SwimmingCreature

Aquatic creatures with depth-based mechanics.

#### Additional Attributes:

- `depth`: Underwater depth in meters

#### Special Methods:

- `dive_to(new_depth)`: Adjusts swimming depth

- `attack(target)`: Override - performs underwater attacks

### 2. FlyingCreature

Aerial creatures with altitude-based mechanics.

#### Additional Attributes:

- `altitude`: Flight height in meters

#### Special Methods:

- `fly_to(height)`: Adjusts flight altitude

- `attack(target)`: Override - performs aerial swoop attacks

### 3. FireCreature

Pyrokinetic creatures with fire-level mechanics.

#### Additional Attributes:

- `fire_level`: Fire intensity (0-100 scale)

#### Special Methods:

- `emit_fire(new_fire_level)`: Increases fire level (capped at 100)

- `attack(target)`: Override - fire-based attacks with damage scaling

### How to Run

```
python creature_simulation.py
```
