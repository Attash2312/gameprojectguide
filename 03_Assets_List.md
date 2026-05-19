# 03 - ASSETS LIST: Free Resources & Import Guide

## ✅ COMPLETE ASSETS CHECKLIST

All assets are **100% FREE** from official sources. No premium subscriptions needed.

---

## 🎭 CHARACTER MODELS & ANIMATIONS

### Character 1: "Xbot" (Robot - Player)
**Source**: Mixamo (Free, no account needed for characters)
**Link**: https://www.mixamo.com/#/?page=1&query=xbot

**Steps to Get**:
1. Visit https://www.mixamo.com
2. Click **"Characters"** (left menu)
3. Search for **"Xbot"**
4. Click on **"Xbot"** character
5. Click **"Download"** button (top right)
6. Select format: **"FBX for Unity"**
7. Click **"Download"**
8. Extract the `.fbx` file

**Import to Unity**:
1. In **Project** window, navigate to `Assets/Characters/Player/`
2. Drag-and-drop the `.fbx` file into this folder
3. Wait for import (5-10 seconds)
4. Check **Inspector** tab:
   - **Rig Type**: Humanoid
   - Click **"Configure"** button
   - Verify bones are mapped correctly
   - Click **"Done"**

---

### Character 2: "Mutant" (Red Enemy)
**Source**: Mixamo
**Link**: https://www.mixamo.com/#/?page=1&query=mutant

**Steps**:
1. Go to Mixamo → Characters
2. Search **"Mutant"**
3. Download as **"FBX for Unity"**
4. Import to `Assets/Characters/Enemies/`

---

### Character 3: "Zombie" (Alternative Enemy)
**Source**: Mixamo
**Link**: https://www.mixamo.com/#/?page=1&query=zombie

**Steps**: Same as above, import to `Assets/Characters/Enemies/`

### If Mixamo Links Fail (Fallback)
If a link is broken, search inside Mixamo using the same keywords (Xbot, Mutant, Zombie).
If Mixamo is unavailable, you can still build the game using Unity primitives:
- **Player**: Capsule
- **Enemy**: Capsule or Sphere
Animations will be skipped, but all scripts and gameplay still work.

---

## 🎬 ANIMATIONS

### Animation Pack: Essential Movements
**Source**: Mixamo (Animations are free)
**Link**: https://www.mixamo.com/#/?page=1&query=idle

For each character, download these animations:

#### For Player (Xbot):
1. **Idle** - https://www.mixamo.com/#/?page=1&query=idle%20standing
   - Click on "Idle Standing 001"
   - Download as FBX
   
2. **Running** - https://www.mixamo.com/#/?page=1&query=running
   - Click on "Running"
   - Download as FBX

3. **Attack** - https://www.mixamo.com/#/?page=1&query=attack%20kick
   - Click on "Kick Attack"
   - Download as FBX

4. **Getting Hit** - https://www.mixamo.com/#/?page=1&query=hit%20reaction
   - Click on "Hit Reaction"
   - Download as FBX

5. **Death** - https://www.mixamo.com/#/?page=1&query=death
   - Click on "Death"
   - Download as FBX

#### For Enemies (Mutant/Zombie):
1. Idle
2. Running
3. Attack
4. Death

**Import Steps**:
1. Create folder: `Assets/Characters/Animations/`
2. Drag animations into folder
3. Each animation will be separate `.fbx` file

---

## 🏞️ ENVIRONMENT & SKYBOX

### Skybox: "Allsky"
**Source**: Allsky Free Skybox
**Link**: https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014

**Direct Download**: https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014

**Steps**:
1. Click **"Add to My Assets"** (requires free Unity account)
2. Go to **"My Assets"** in Asset Store
3. Click **"Import"**
4. Unity will download automatically
5. In pop-up window, click **"Import"** again
6. Navigate to `Assets/Skyboxes/` → skybox files appear
7. Select one skybox material (e.g., "AllSky_Dusk" or "AllSky_Sunny")

**Apply to Scene**:
1. In **Hierarchy**, select **Main Camera**
2. In **Inspector** → **Background Type**: Change to **Skybox**
3. Assign the selected skybox material

### Skybox Fallback (No Asset Store)
If the Asset Store import fails, use the built-in skybox:
1. **Window → Rendering → Lighting**
2. **Environment** → **Skybox Material** → select **Default-Skybox** (built-in)
3. This is lightweight and mobile-friendly

---

### Terrain Textures: "Terrain Tools"
**Source**: Unity Built-in
**Link**: https://assetstore.unity.com/packages/tools/terrain/terrain-sample-asset-pack-145808

**Alternative**: Use free material from **Poly Haven**
- Link: https://polyhaven.com/
- Search: "grass" or "dirt"
- Download 2K resolution PBR texture

**Import Steps**:
1. Download zip from link
2. Drag textures to `Assets/Textures/`
3. Follow `04_Scene_Design.md` for application

---

## ⭐ PARTICLES & EFFECTS (UNITY PARTICLE SYSTEM)

### Option A: No-Download Particle System (Recommended for mobile)

You can build all effects using Unity's built-in **Particle System** (no external assets).
This keeps the project light and avoids broken asset links.

Use the step-by-step setup in `09_Effects_and_Visuals.md` to create:
- Hit particles
- Coin collection particles
- Death particles

### Option B: Particle FX Pack (External)
### Particle FX Pack: "Cartoon FX"
**Source**: Cartoon FX Free
**Link**: https://assetstore.unity.com/packages/vfx/particles/cartoon-fx-free-143017

**Steps**:
1. Add to My Assets
2. Import to project
3. Locate particles in `Assets/CartoonFX/` (or similar)
4. Copy useful particles to `Assets/Particle Systems/`

**Essential Particles** (to create or use from pack):
- ✅ Hit particle (red/orange sparks)
- ✅ Coin collection sparkle (yellow)
- ✅ Death explosion (white/blue)
- ✅ Enemy spawn (green)

---

### Alternative: Free Particles from Poly Haven
**Link**: https://polyhaven.com/a/spark1
- Download free particle textures
- Create simple particles using Unity built-in system

---

## 🪙 COIN MODEL

### Option 1: Simple Cube (Fastest)
- Use Unity default cube
- Scale: (0.3, 0.3, 0.3)
- Material: Yellow/Gold

### Option 2: Free 3D Model
**Source**: Sketchfab (Free models)
**Link**: https://sketchfab.com/search?q=coin&type=models&license=free

**Steps**:
1. Search "coin"
2. Filter by **"Downloadable"**
3. Filter by **"CC0"** or **"CC by"** (free licenses)
4. Download in **".fbx"** or **".obj"** format
5. Import to `Assets/Prefabs/Coins/`

---

## 🎵 AUDIO (Optional for Phase 1)

### Sound Effects: "Mixkit"
**Source**: Mixkit
**Link**: https://mixkit.co/free-sound-effects/

**Useful SFX**:
- Coin collect: https://mixkit.co/free-sound-effects/collect/
- Enemy attack: https://mixkit.co/free-sound-effects/hit/
- Player death: https://mixkit.co/free-sound-effects/death/

**Import**: Drag .mp3 files to `Assets/Audio/`

*Note: Audio is optional for this project. Focus on core gameplay first.*

---

## 📋 IMPORT CHECKLIST

Before moving to `04_Scene_Design.md`, ensure you have:

| Asset | Location | Status |
|-------|----------|--------|
| Xbot Character | `Assets/Characters/Player/` | ✅ |
| Mutant Character | `Assets/Characters/Enemies/` | ✅ |
| Player Animations (5x) | `Assets/Characters/Animations/` | ✅ |
| Enemy Animations (4x) | `Assets/Characters/Animations/` | ✅ |
| Skybox Material | `Assets/Skyboxes/` | ✅ |
| Terrain Texture | `Assets/Textures/` | ✅ |
| Particle Sprites | `Assets/Particle Systems/` | ✅ |
| Coin Model | `Assets/Prefabs/Coins/` | ✅ |

---

## ⚠️ COMMON IMPORT ISSUES

| Problem | Solution |
|---------|----------|
| "File not found" | Download manually from links provided |
| FBX won't import | Ensure Unity can read FBX (should be automatic) |
| Animation not working | Check rig type is "Humanoid" in Import settings |
| Skybox looks weird | Check Material is assigned correctly |
| Missing textures on model | Re-import with "Embedded Materials" option |

---

## 💡 PRO TIPS

1. **Mixamo requires login**: Create free account at https://www.mixamo.com/auth/register
2. **All assets are actually free**: No credit card needed ever
3. **Download multiple versions**: Get different colors/models for variety
4. **Keep original files**: Store downloaded .fbx files outside Unity for backup
5. **Check file sizes**: Most free models are < 5MB each

---

## 📝 NEXT STEPS

1. Download and import ALL assets from this document
2. Check they appear in correct folders in Unity
3. Move to `04_Scene_Design.md` to set up your game scene

---

**Total Download Time**: 15-30 minutes (depends on internet speed)
**Total Import Time**: 5-10 minutes

**Once complete, you'll have all assets ready for scene building!**
