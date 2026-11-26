# 16-Bit 3D Game in Java

A retro 16-bit style 2D role-playing game featuring tile-based exploration, collectible items, interactive gameplay mechanics, and background audio.

---

### Key Features

- **Retro 16-Bit Art & Tilemaps:** Grid-based world exploration with animated character movement and collision detection.
- **Collectibles & Progression:** Interactive items, pickups, and inventory/score tracking.
- **Audio:** Background music and sound effects integrated into the game loop.

---

### Tech Stack

- **Language:** Java
- **Graphics / Libraries:** Java Swing, Java AWT

---

# Running Instructions

1. Clone the repository:
   ```bash
   git clone [https://github.com/PrinceA08999/Adventure-RPG.git](https://github.com/PrinceA08999/Adventure-RPG.git)
   cd Adventure-RPG
   ```

2. Compile the source files:
   ```bash
   javac -d out $(find . -name "*.java")
   ```
   (On windows Powershell:)
   ```
   New-Item -ItemType Directory -Force -Path out
   Get-ChildItem -Recurse -Filter *.java | ForEach-Object { javac -d out $_.FullName }
   ```

3. Run the main class:
   ```bash
   java -cp out com.mime.minefront.Display
   ```