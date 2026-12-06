#  Super Mario DOS – 8086 Assembly Game

A classic Super Mario-inspired platform game developed using **8086 Assembly Language** and **NASM Assembler**. The game runs in DOSBox and features custom graphics, character movement, jumping physics, enemies, collectibles, power-ups, sound effects, and a scrolling game environment.

---

## 🎮 Game Overview

Super Mario DOS recreates the classic platform gaming experience using low-level assembly programming.

The player controls Mario through a scrolling level, avoids enemies, collects coins, activates blocks, gains power-ups, and tries to reach the flagpole to complete the level.

The game is developed as a modular assembly project, with different `.asm` files handling graphics, physics, input, enemies, collision detection, sound, and game states.

---

## ✨ Features

- **Mario Movement:** Walk, run, accelerate, and move in both directions.
- **Jumping & Gravity:** Custom jumping mechanics and gravity-based movement.
- **Scrolling Camera:** Smooth horizontal camera scrolling across the level.
- **Enemy AI:** Goomba and Koopa enemies with movement and collision behavior.
- **Power-Ups:** Collect mushrooms to transform into Super Mario.
- **Coins & Collectibles:** Collect coins and increase your score.
- **Interactive Blocks:** Hit question blocks and break bricks when powered up.
- **Collision Detection:** Detect collisions with enemies, platforms, walls, and level objects.
- **Scoring System:** Earn points through coins, enemies, blocks, and remaining time.
- **Health & Lives:** Manage Mario's health and available lives.
- **HUD Display:** Real-time score, coins, lives, and timer.
- **Sound Effects:** Custom PC speaker sounds for jumping, collecting coins, stomping enemies, power-ups, damage, and winning.
- **Game States:** Title screen, gameplay, pause, winning screen, and game-over screen.

---

## 🖼️ Screenshots

### Main Menu
<img width="624" height="414" alt="image" src="https://github.com/user-attachments/assets/00c17f29-1f12-41c9-bae0-9ebcf9a60a3c" />



### Gameplay
<img width="624" height="415" alt="image" src="https://github.com/user-attachments/assets/d916dfa1-bbcb-4cf4-b574-90c9502b84b7" />

###Only one life left
<img width="624" height="409" alt="image" src="https://github.com/user-attachments/assets/492eeed9-3cba-4774-bc3c-15fc593779ce" />

###Game end
<img width="624" height="412" alt="image" src="https://github.com/user-attachments/assets/4ed03fee-4b1e-4b84-bf27-493df4613e9a" />





## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 8086 Assembly Language | Core game development |
| NASM Assembler | Assembling the source code |
| DOSBox | Running the DOS game |
| VGA Mode 13h | Graphics rendering |
| BIOS & DOS Interrupts | Keyboard and system interaction |
| PC Speaker | Sound effects |

---

## 🎹 Game Controls

| Key | Action |
|---|---|
| Enter | Start the game / Play again |
| ← Left Arrow | Move Mario left |
| → Right Arrow | Move Mario right |
| Left Shift | Run |
| Spacebar | Jump |
| P | Pause / Resume |
| Esc | Exit the game |


## Installation & Execution

### Requirements

- Windows operating system
- DOSBox
- NASM Assembler
- Project source files

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Open DOSBox

Navigate to the folder containing your project.

For example, if your project is located at `C:\MARIO`, mount it in DOSBox:

```dos
mount c c:\MARIO
c:
```

### Step 3: Assemble the Program

Run the following command:

```dos
nasm -f bin mario.asm -o MARIO.COM
```

### Step 4: Run the Game

```dos
MARIO.COM
```

Enjoy playing Super Mario DOS!

---

##  Technical Implementation

This project demonstrates several important concepts of low-level programming and computer organization.

### 1. VGA Graphics

- Uses VGA Mode 13h.
- Screen resolution: 320 × 200 pixels.
- Supports 256 colors.
- Uses a framebuffer for drawing game graphics.

### 2. Game Physics

- Horizontal acceleration and friction.
- Jumping velocity and gravity.
- Maximum falling speed.
- Ground, wall, and ceiling collision handling.
- 8.8 fixed-point representation for movement calculations.

### 3. Interrupt Handling

- Custom keyboard interrupt handler (INT 09h).
- Custom timer interrupt handler (INT 08h).
- Saves and restores original interrupt vectors.
- Tracks keyboard input in real time.

### 4. Enemy System

- Goomba and Koopa enemy types.
- Enemy movement and direction handling.
- Enemy interaction and collision detection.
- Stomp mechanics and shell behavior.

### 5. Sound System

- PC speaker sound generation.
- Programmable Interval Timer (PIT).
- Custom sound sequences for different game events.

---

## 🎯 Learning Outcomes

Through this project, we explored and implemented:

- 8086 Assembly Language programming.
- Memory addressing and register operations.
- BIOS and DOS interrupts.
- Hardware-level keyboard input.
- VGA graphics and framebuffer manipulation.
- Game physics and collision detection.
- Modular assembly programming.
- Real-time game loop implementation.
- Low-level sound generation.

---

## 👩‍💻 Project Team

**Developed by:**

- Maira Ijaz
- Rahat Imtiaz
- Hina Irfan



