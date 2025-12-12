# 🎯 Aim Trainer (Pygame)

A fast-paced Aim Trainer built using Pygame.  
Targets appear dynamically, grow and shrink, and the player must click them before they disappear.  
The game tracks **speed, accuracy, hits, misses, and total time**, giving a performance summary at the end.

This project imitates small parts of real aim-training tools used for FPS games.

---

## 🚀 Features

- 🔵 **Dynamic targets** that grow and shrink  
- 🖱 **Click detection with collision logic**  
- 🧮 **Speed tracking** (targets per second)  
- 🎯 **Accuracy calculation**  
- ❤️ **Lives system** — miss 3 and the game ends  
- 🕒 **Top bar UI** showing:
  - Time  
  - Speed  
  - Hits  
  - Lives  
- 🧼 **Clean end screen with stats**  
- 🎮 Smooth animations at 60 FPS  

---

## 📷 How it Works

- Targets are spawned every fixed interval (`TARGET_INCREMENT`)
- Each target grows until it reaches max size, then begins shrinking
- If it fully shrinks → player loses a life  
- Clicking on a target removes it and counts as a hit
- All clicks count toward accuracy

---

## 🧠 Skills Demonstrated
- Game loop architecture (60 FPS)
- Pygame animations & events
- Collision detection (distance formula)
- UI rendering with fonts
- Timer events & real-time updates
- Performance tracking logic
- Clean object-oriented design (Target class)

---

## ▶️ Run the Game

### **1. Install Pygame**
```bash
pip install pygame
```
### **2. Run the script**
```bash
python aim_trainer.py
```
