# 🧊 CubeRun

**CubeRun** is a dynamic 2D platformer game developed in C++ using the **SFML** (Simple and Fast Multimedia Library). In this game, you control a character that must navigate across platforms that constantly move toward the player, creating a challenging "endless runner" experience.

## 🎮 Gameplay Features
- **Dynamic World:** Platforms are procedurally generated and move continuously, ensuring that no two gaming sessions are the same.
- **Physics-based Movement:** The game features a gravity system and jump mechanics, with a state-based "on-ground" check for precise character control.
- **Procedural Generation:** The height and gap spacing between platforms are randomized, providing an escalating level of difficulty.
- **Character Design:** The player character features a stylized cubic design with animated facial elements.

## 🛠 Technical Stack
The project is built with **C++** and leverages the following **[SFML](https://www.sfml-dev.org/)** components:
- **Graphics:** `sf::RectangleShape` and `sf::CircleShape` for rendering the character and environment.
- **Collision Detection:** Uses `sf::FloatRect` and intersection logic to handle platform landings.
- **Data Management:** `std::vector` is used to manage the pool of active platforms efficiently.
- **Randomization:** Uses `rand()` and `srand()` to create procedural platform layouts.

## 📦 How to Compile and Run
To build the project, ensure you have **SFML** and a C++ compiler (like `g++`) installed on your system.

### Compilation
Open your terminal in the project directory and run:
```bash
g++ main.cpp -o CubeRun -lsfml-graphics -lsfml-window -lsfml-system
