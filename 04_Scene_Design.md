# 04 - SCENE DESIGN: Building Your Arena

## 🎬 OVERVIEW

In this section, you'll create the game arena where all action takes place. We'll build:
- ✅ Flat arena ground with textures
- ✅ Boundaries/walls
- ✅ Lighting system
- ✅ Skybox
- ✅ Spawn points

---

## 📐 STEP 1: CREATE THE ARENA GROUND

### 1.1 Create Ground Plane
1. In **Hierarchy** window, right-click in empty space
2. Select **3D Object → Cube**
3. Name it: `Arena_Ground`
4. In **Inspector**, set Transform properties:
   - **Position**: X=0, Y=0, Z=0
   - **Scale**: X=50, Y=1, Z=50 (creates a flat platform)
5. Press **Enter** to confirm

### 1.2 Create Material for Ground
1. In **Project** window, navigate to `Assets/Materials/Environment/`
2. Right-click → **Create → Material**
3. Name it: `Mat_Ground`
4. In **Inspector**:
   - **Base Map Color**: Set to Grass Green (RGB: 34, 139, 34)
   - **Smoothness**: 0.6
   - **Metallic**: 0 (fully non-metallic)

### 1.3 Apply Material to Ground
1. Select `Arena_Ground` in Hierarchy
2. In **Inspector** → **Mesh Renderer** component
3. Drag `Mat_Ground` material into the **Material** slot

### 1.4 Add Physics Collider
1. Select `Arena_Ground` in Hierarchy
2. In **Inspector** → Click **"Add Component"** button
3. Search for **"Mesh Collider"** and add it
4. Check **"Convex"** option (for physics simulation)

---

## 🌳 STEP 2: CREATE ARENA BOUNDARIES

### 2.1 Create Boundary Walls
We'll create 4 walls around the arena using cubes:

**Wall 1 (North)**:
1. Right-click in Hierarchy → **3D Object → Cube**
2. Name: `Wall_North`
3. Transform:
   - Position: X=0, Y=1, Z=25
   - Scale: X=50, Y=3, Z=1
   - Rotation: X=0, Y=0, Z=0
4. Add **Box Collider**

**Wall 2 (South)**:
1. Duplicate Wall_North (Ctrl+D)
2. Name: `Wall_South`
3. Position: X=0, Y=1, Z=-25
4. Scale: X=50, Y=3, Z=1

**Wall 3 (East)**:
1. Duplicate Wall_North
2. Name: `Wall_East`
3. Position: X=25, Y=1, Z=0
4. Scale: X=1, Y=3, Z=50

**Wall 4 (West)**:
1. Duplicate Wall_North
2. Name: `Wall_West`
3. Position: X=-25, Y=1, Z=0
4. Scale: X=1, Y=3, Z=50

### 2.2 Create Boundary Material
1. Create material: `Mat_Boundary` (RGB: 139, 69, 19 - Brown)
2. Apply to all walls

### 2.3 Add Colliders to Walls
Select each wall → **Add Component → Box Collider**
(Should happen automatically if you duplicated properly)

---

## 💡 STEP 3: LIGHTING SETUP

### 3.1 Delete Existing Light
1. In **Hierarchy**, if you see **"Directional Light"** object:
   - Right-click → **Delete**

### 3.2 Add Main Directional Light
1. Right-click in Hierarchy → **3D Object → Light → Directional Light**
2. Name: `Light_Main`
3. In **Inspector**:
   - **Intensity**: 1.2
   - **Color**: White (RGB: 255, 255, 255)
   - **Position**: X=10, Y=20, Z=-10 (creates soft shadows)
   - **Rotation**: X=50, Y=-30, Z=0

### 3.3 Add Ambient Light (for overall brightness)
1. Click **"Window"** menu → **"Rendering"** → **"Lighting"**
2. In **Lighting** panel:
   - **Environment Lighting**:
     - **Ambient Color**: Set to light gray (RGB: 200, 200, 200)
     - **Intensity**: 0.5

### 3.4 Bake Lighting (for performance)
1. In **Lighting** panel, go to **"Baked Lightmap"** section
2. Check **"Baked Global Illumination"**
3. Click **"Generate Lighting"** (bottom of panel)
4. Wait 30 seconds for processing

---

## 🌅 STEP 4: SKYBOX SETUP

### 4.1 Assign Skybox Material
Assuming you imported Allsky skybox from `03_Assets_List.md`:

1. In **Project** window, navigate to skybox materials
   - Usually: `Assets/Allsky/Sky Objects/` (or similar)
2. Find a skybox you like (e.g., `AllSky_Dusk.mat`)

### 4.2 Apply to Camera
1. In **Hierarchy**, select **Main Camera**
2. In **Inspector** → Click **"Add Component"**
3. Search for **"Sky and Fog"** component and add it

### 4.3 Alternative: Set in Lighting Panel
1. Open **Lighting** panel (**Window → Rendering → Lighting**)
2. Go to **"Environment"** tab
3. **Skybox Material**: Drag your skybox material here
4. **Intensity**: Set to 1.0

---

## 🎨 STEP 5: CREATE SPAWN POINTS (for enemies and coins)

### 5.1 Create Empty Spawn Point Markers
These are invisible markers where enemies/coins spawn:

1. Right-click in Hierarchy → **Create Empty**
2. Name: `SpawnPoint_1`
3. Position: X=15, Y=0, Z=15
4. Repeat 7 more times at different positions:
   - SpawnPoint_2: X=-15, Y=0, Z=15
   - SpawnPoint_3: X=15, Y=0, Z=-15
   - SpawnPoint_4: X=-15, Y=0, Z=-15
   - SpawnPoint_5: X=0, Y=0, Z=20
   - SpawnPoint_6: X=0, Y=0, Z=-20
   - SpawnPoint_7: X=20, Y=0, Z=0
   - SpawnPoint_8: X=-20, Y=0, Z=0

### 5.2 Create Parent Container
1. Right-click in Hierarchy → **Create Empty**
2. Name: `SpawnPoints`
3. Drag all SpawnPoint_1 through SpawnPoint_8 into `SpawnPoints`
4. This keeps hierarchy organized

---

## 👤 STEP 6: PLACE PLAYER CHARACTER

### 6.1 Add Player to Scene
1. In **Project**, navigate to `Assets/Characters/Player/`
2. Select **Xbot.fbx** model
3. Drag into the **Hierarchy** or **Scene**
4. Name it: `Player`
5. Set Position: X=0, Y=0, Z=0 (center of arena)

### 6.2 Scale Player
1. Select `Player` in Hierarchy
2. Set **Scale**: X=1, Y=1, Z=1 (keep normal size)

### 6.3 Add Rigidbody to Player
1. Select `Player`
2. **Add Component → Rigidbody**
3. In **Inspector**:
   - **Mass**: 80
   - **Drag**: 5 (air resistance)
   - **Angular Drag**: 5
   - **Constraints**: Check "Freeze Rotation" X, Y, Z (prevent spinning)

### 6.4 Add Collider to Player
1. Select `Player` (make sure to click on `Player` object, not a bone)
2. **Add Component → Capsule Collider**
3. In **Inspector**:
   - **Height**: 2
   - **Radius**: 0.4
   - **Center**: X=0, Y=1, Z=0

**IMPORTANT**: If collider is attached to a bone, move it to the root object:
1. Check the imported model has a root node
2. Click the model in Hierarchy to expand its hierarchy
3. Make sure Rigidbody and Collider are on the TOP parent object

---

## 📦 STEP 7: CREATE COIN PREFAB

### 7.1 Create Coin Object
1. Right-click in Hierarchy → **3D Object → Cube**
2. Name: `Coin`
3. Set **Scale**: X=0.3, Y=0.3, Z=0.3
4. Set **Position**: X=10, Y=1, Z=10 (test position)

### 7.2 Create Coin Material
1. Create material: `Mat_Coin` (RGB: 255, 215, 0 - Gold)
2. **Smoothness**: 0.9 (shiny)
3. **Metallic**: 0.8 (metallic shine)

### 7.3 Apply Material
1. Select `Coin`
2. In **Inspector → Mesh Renderer**, assign `Mat_Coin`

### 7.4 Add Collider & Script
1. Select `Coin`
2. **Add Component → Sphere Collider**
3. Check **"Is Trigger"** (coins don't collide, they trigger collection)

### 7.5 Convert to Prefab
1. Select `Coin` object in Hierarchy
2. Drag into `Assets/Prefabs/Coins/` folder
3. Delete the instance in Hierarchy
4. Now you have a reusable `Coin` prefab

---

## 🎮 STEP 8: VERIFY SCENE LAYOUT

### Checklist in Hierarchy
- ✅ Arena_Ground
- ✅ Wall_North, Wall_South, Wall_East, Wall_West
- ✅ Light_Main (Directional Light)
- ✅ Main Camera
- ✅ Player (with Rigidbody & Collider)
- ✅ SpawnPoints (with children 1-8)
- ✅ Coin prefab created

### Quick Visual Test
1. Press **Play** button
2. You should see:
   - Brown arena with green ground
   - Nice skybox above
   - Character standing in center
   - 4 brown walls around edges
   - Good lighting with shadows

3. Press **Play** again to stop

---

## ⚙️ STEP 9: CAMERA SETUP

### 9.1 Position Main Camera
1. Select **Main Camera** in Hierarchy
2. Set Transform:
   - **Position**: X=0, Y=12, Z=-8
   - **Rotation**: X=50, Y=0, Z=0
3. This creates a good isometric angle to watch the player

### 9.2 Adjust Camera FOV
1. Select **Main Camera**
2. In **Inspector** → **Camera** component:
   - **Field of View**: 60 (wider view)

### 9.3 Test Camera
Press **Play** - you should see the full arena clearly

---

## 📝 SAVE YOUR SCENE

Press **Ctrl + S** to save

---

## ✅ COMPLETION CHECKLIST

- ✅ Arena ground created and textured
- ✅ 4 boundary walls placed
- ✅ Lighting set up with shadows
- ✅ Skybox applied
- ✅ Player character placed with physics
- ✅ Coin prefab created
- ✅ 8 spawn points placed
- ✅ Camera positioned correctly
- ✅ Scene saved

---

## 📊 VISUAL REFERENCE

```
Top View of Arena:
    
    ┌─────────────────────┐
    │  Wall_North         │
    │  ┌───────────────┐  │
    │  │   Player(X)   │  │
    │  │   in center   │  │
    │  │   Green       │  │
    │  │   Floor       │  │
    │  │ SpawnPoints   │  │
    │  │ around edges  │  │
    │  └───────────────┘  │
    │                     │
    └─────────────────────┘
    Wall_West         Wall_East
    
Side View:
    Light (High)
         \
          \ (Casting shadows)
    ┌──────────────────┐
    │   Skybox         │
    ├──────────────────┤
    │   Player         │ Camera angle
    │   Ground         │
    │   Colliders      │
    └──────────────────┘
```

---

## ⚠️ TROUBLESHOOTING

| Problem | Solution |
|---------|----------|
| Character fell through ground | Add Rigidbody **before** placing on ground |
| No shadows visible | Increase Light Intensity to 1.5 |
| Skybox looks weird | Make sure material is applied to Camera |
| Scene is too dark | Increase Ambient Light Intensity |
| Can't see character | Adjust Camera position (use X=0, Y=15, Z=-10) |

---

## 🎉 NEXT STEPS

Your scene is now ready! Move to:
1. `05_Player_Controller.md` - Add player movement
2. `06_AI_Enemies.md` - Add enemies with NavMesh
3. `07_Gameplay_Systems.md` - Add spawning and scoring

---

**Scene building complete! This is your game's foundation.** ✨
