# Bomberman

A grid-based arcade game written in C++ with SFML as part of an object-oriented programming course. The player navigates levels, places bombs, avoids enemies and collects power-ups.

## Implementation

- Enemy pathfinding using breadth-first search (BFS).
- Collision detection using bounding-box intersection and double dispatch.
- Texture, font and sound caching through a resource manager.
- Polymorphic game objects with smart-pointer ownership.
- Text-based level loading and progression.

### Pathfinding

The enemy searches the grid for a route to the player. BFS visits walkable neighboring cells using a queue and records their predecessors. Once the destination is reached, the path is reconstructed and used for movement.

## Source code

| Component | Responsibility |
| --- | --- |
| [Enemy](src/GameObjects/Enemy.cpp) | Pathfinding and enemy movement |
| [World](src/World.cpp) | Map state, level loading and collisions |
| [GameController](src/Managers/GameController.cpp) | Main loop, input and game states |
| [Game objects](src/GameObjects) | Player, enemies, bombs and obstacles |
| [Resources](resources) | Level files, graphics and audio |

## Build and run

Requirements: CMake 3.26+, a C++23-capable compiler, Ninja and SFML 2.6.1 matching the compiler and architecture.

From an x64 Native Tools Command Prompt for Visual Studio on Windows:

```bat
git clone https://github.com/Amnilz/Bomberman-clone.git
cd Bomberman-clone
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSFML_LOCATION=C:/path/to/SFML-2.6.1
cmake --build build
cd build
oop1_project.exe
```

Replace the SFML path with your installation directory. Run from the build directory so relative resource paths resolve. The build configuration is intended for Windows; other platforms are not verified.

## Notes

The [original project notes](README.txt) contain additional class descriptions and level format details.

Developed by Amnon Yaakov as an academic project. This is an educational remake, not an official Bomberman release. Third-party game assets belong to their respective rights holders.
