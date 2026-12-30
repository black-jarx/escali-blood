# Escape from Ali - Blood Port

A console-based port of the "اهرب من علي" (Escape from Ali) game written in the Blood programming language.

## Game Features

- **Two-floor mansion** - Navigate between floors using stairs in the center
- **3 keys to collect** - Find all keys to unlock the exit on Floor 2
- **Pursuer AI** - Ali chases you and gets 25% faster every 15 seconds
- **Flashlight** - Toggle with `f` to see in a 5-cell radius
- **Stamina system** - Sprint (uppercase WASD) drains stamina, walking regenerates it
- **Arabic/English messages** - Original Arabic text preserved

## Controls

| Key | Action |
|-----|--------|
| `w` `a` `s` `d` | Move up/left/down/right |
| `W` `A` `S` `D` | Sprint (uses stamina) |
| `f` | Toggle flashlight |
| `h` | Show/hide help |
| `r` | Restart game |
| `q` | Quit |

## Building

### Prerequisites

- **Windows**: Visual Studio 2022 Build Tools + Windows 11 SDK + LLVM 18+
- **Linux**: clang-18, lld-18, libssl-dev

### Local Build

```bash
# Install Blood
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
# Windows PowerShell:
irm https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1 | iex

export PATH="$HOME/.local/blood/bin:$PATH"  # or %LOCALAPPDATA%\Programs\Blood\bin on Windows

# Build
blood pkg lock
blood build --release -o escali_game
```

### GitHub Actions

The repository includes a workflow (`.github/workflows/build.yml`) that:
- Builds Windows x64 executable on `windows-latest`
- Tests on Ubuntu Linux
- Uploads artifacts for both platforms

Trigger manually via Actions tab or push to main branch.

## Project Structure

```
escali_game/
├── main.blood          # Complete game implementation (single file)
├── package.blood       # Package configuration
├── .github/workflows/
│   └── build.yml       # CI/CD pipeline
└── README.md
```

## Game Logic Overview

The game is implemented in a single `main.blood` file containing:

1. **Constants** - Game dimensions, speeds, stamina values
2. **Data Types** - `CellType`, `Position`, `Player`, `Enemy`, `Key`, `FloorMap`, `GameState`
3. **Map Generation** - Procedural walls with border and internal maze walls
4. **Key Placement** - Random positions avoiding player/enemy spawns
5. **Player Update** - Movement, sprinting, key collection, floor transitions, exit checking
6. **Enemy AI** - Alert levels (Safe/Suspicious/Chasing), pathfinding toward player, floor switching
7. **Rendering** - ANSI terminal graphics with flashlight effect
8. **Main Loop** - Input handling, game state updates, win/lose conditions

## Blood Language Notes

This port demonstrates:
- `@derive` for automatic trait implementation
- Linear types and ownership (`mut` parameters, move semantics)
- `needs`/`fails` effect system for I/O and errors
- Procedural generation with `std.rand`
- ANSI terminal control sequences for graphics
- Pattern matching on enums and options

## Original Game

Based on the HTML5 game "اهرب من علي" featuring:
- First-person 3D chase horror
- Procedural palace with two floors
- Audio-based proximity detection
- Speed-increasing pursuer

This Blood port is a faithful 2D console adaptation preserving all core mechanics.

## License

MIT License - Feel free to modify and distribute.