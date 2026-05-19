# 01 - PROJECT OVERVIEW: Survivor Arena

## 🎮 GAME CONCEPT

**Survivor Arena** is a fast-paced 3D survival game where the player must:
- **Navigate** an arena filled with randomly spawning enemies
- **Collect coins** for points
- **Survive as long as possible** without being caught
- **Defeat enemies** by touching them with raycasts or collision
- **Use both keyboard and touch controls** for mobile playability

**Target Platform**: Windows (with Android APK generation)
**Game Duration**: Endless arcade-style gameplay
**Target Audience**: Mobile/PC casual gamers

---

## 🎯 FEATURE MAP TO REQUIREMENTS

| Requirement | Implementation | Where in Code |
|-------------|-----------------|---------------|
| **Random Spawning** | Enemies spawn at random positions every 5s | `SpawnManager.cs` |
| **Asset Imports** | Mixamo characters, Skybox, Particles | `03_Assets_List.md` |
| **Viewport Responsive** | Canvas scales to screen size | `UIManager.cs` |
| **Anchor-based UI** | HUD anchored to top/corners | `UIManager.cs` |
| **Raycasting** | Attack detection & coin collection | `PlayerController.cs` |
| **Mixamo Characters** | Idle, Run, Attack animations | `08_Animations.md` |
| **GameObject Animations** | Enemy attack animation on hit | `AnimatorController.cs` |
| **Materials/Textures** | Applied to terrain, enemies, coins | `04_Scene_Design.md` |
| **Skybox/Particles** | Skybox + spawn/hit particles | `09_Effects_and_Visuals.md` |
| **Mouse & Touch** | Keyboard WASD + Touch input | `05_Player_Controller.md` |
| **NavMesh AI** | Enemies patrol & chase player | `06_AI_Enemies.md` |
| **Physics/Rigidbody** | Character movement, colliders | `05_Player_Controller.md` |
| **Coroutines** | Spawn delays, cooldowns, effects | `10_Coroutines.md` |

**Total Coverage: 100% ✓**

---

## 🎮 GAMEPLAY LOOP

```
START GAME
↓
[Update HUD with Score/Time]
↓
[Spawn Enemy Every 5 Seconds] → Random Position on Arena
↓
[Player Controls Character] 
  ├─ WASD Movement (Keyboard)
  ├─ Touch Joystick (Mobile)
  └─ Tap Screen to Attack (Raycast)
↓
[Enemy AI Behavior]
  ├─ If See Player (Raycast) → Chase with NavMesh
  └─ If Close → Attack
↓
[Collision Detection]
  ├─ Enemy Hit Player → Lose HP, Knockback
  ├─ Player Attack Hit Enemy → Enemy Dies, +100 Points
  └─ Player Touch Coin → +50 Points
↓
[Particle Effects on Hit]
  ├─ Blood splash when hit
  ├─ Coin sparkle on collection
  └─ Enemy death explosion
↓
[Check Game Over]
  ├─ If HP ≤ 0 → Game Over Screen
  ├─ If Time > 0 → Continue Loop
  └─ Show Final Score
```

---

## 📊 DIFFICULTY PROGRESSION

- **Wave 1** (0-30s): 1 enemy spawning
- **Wave 2** (30-60s): 2 enemies spawning
- **Wave 3** (60+s): 3 enemies spawning + faster movement

---

## 🎨 VISUAL STYLE

- **Low-poly 3D characters** (Mixamo free models)
- **Bright skybox** for pleasant atmosphere
- **Particle effects** for impacts and collection
- **Minimalist UI** with clear HUD info
- **Color coding**: Green (player), Red (enemies), Yellow (coins)

---

## 📱 PLATFORM SUPPORT

- ✅ **Windows Standalone**
- ✅ **Android (APK)**
- ✅ **Responsive UI** for different screen sizes
- ✅ **Touch & Mouse** controls

---

## ⏱️ ESTIMATED DEVELOPMENT TIME

- **Complete Beginner**: 4-6 hours
- **Some Experience**: 2-3 hours
- **Testing & Polish**: 1-2 hours

---

## 📝 SUCCESS CRITERIA

After completing this project, you should have:
1. ✅ A playable game (at least 2 minutes of gameplay)
2. ✅ Working enemy AI with NavMesh
3. ✅ Responsive UI that works on mobile
4. ✅ Particle effects and visual polish
5. ✅ Both touch and keyboard input
6. ✅ Android APK ready to submit
7. ✅ All 13 concepts demonstrated in code

---

**Next Step**: Go to `02_Project_Setup.md` to install Unity and create the project.
