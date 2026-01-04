# Snake Game

A classic Snake game implementation in C for Windows console.

## Features

- Console-based gameplay with ASCII graphics
- Smooth snake movement with collision detection
- Food spawning and score tracking
- Player name input and final score display
- Boundary and self-collision detection

## Controls

- `W` - Move Up
- `S` - Move Down  
- `A` - Move Left
- `D` - Move Right
- `Q` - Quit Game

## Game Elements

- `o` - Snake body
- `@` - Food
- `#` - Walls/Boundaries

## Requirements

- Windows OS
- C compiler (GCC, MinGW, or Visual Studio)
- Windows console with `conio.h` and `windows.h` support

## Compilation

```bash
gcc snakegamev.c -o snakegame.exe
```

## How to Play

1. Run the executable: `snakegame.exe`
2. Use WASD keys to control the snake
3. Eat food (`@`) to grow and increase score
4. Avoid hitting walls or yourself
5. Enter your name when game ends to see final score

## Game Configuration

- Game area: 40x20 characters
- Initial snake length: 5 segments
- Game speed: 200ms delay between moves

## Technical Details

- Written in C using standard libraries
- Uses Windows-specific functions for console manipulation
- Implements basic game loop with input, logic, and rendering phases
- Score calculated as snake length minus initial length (5)

## Author

Sanjay