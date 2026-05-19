# 04 - Scene Design: Zombie Arena (URP)

## Goal

Create a small arena scene with ground, walls, lighting, skybox, spawn points, and player placement.

## Step 1: Arena Ground

1. Hierarchy > Create > 3D Object > Cube
2. Name it Arena_Ground
3. Transform:
   - Position: (0, 0, 0)
   - Scale: (50, 1, 50)

Material:
1. Create material Mat_Ground in Assets/Materials/Environment
2. Shader: Universal Render Pipeline/Lit
3. Base Color: Grass green (34, 139, 34)
4. Metallic: 0
5. Smoothness: 0.6
6. Assign to Arena_Ground

Collider:
- Add Box Collider (default)

## Step 2: Arena Walls

Create four wall cubes:
- Wall_North at (0, 1, 25) scale (50, 3, 1)
- Wall_South at (0, 1, -25) scale (50, 3, 1)
- Wall_East at (25, 1, 0) scale (1, 3, 50)
- Wall_West at (-25, 1, 0) scale (1, 3, 50)

Material:
1. Create Mat_Boundary in Assets/Materials/Environment
2. Shader: Universal Render Pipeline/Lit
3. Base Color: Brown (139, 69, 19)
4. Assign to all walls

## Step 3: Lighting

1. Delete existing lights if needed
2. Create Directional Light named Light_Main
3. Rotation: (50, -30, 0)
4. Intensity: 1.2
5. Shadows: Hard

Ambient light:
1. Window > Rendering > Lighting
2. Environment > Ambient Color: Light gray

## Step 4: Skybox (URP)

1. Window > Rendering > Lighting
2. Environment > Skybox Material: assign AllSky material
3. Main Camera > Background Type: Skybox

## Step 5: Spawn Points

Create empty objects:
- SpawnPoint_1 (15, 0, 15)
- SpawnPoint_2 (-15, 0, 15)
- SpawnPoint_3 (15, 0, -15)
- SpawnPoint_4 (-15, 0, -15)
- SpawnPoint_5 (0, 0, 20)
- SpawnPoint_6 (0, 0, -20)
- SpawnPoint_7 (20, 0, 0)
- SpawnPoint_8 (-20, 0, 0)

Create parent object SpawnPoints and place all spawn points under it.

## Step 6: Player Placement

1. Drag Mixamo player model into scene
2. Name it Player
3. Position: (0, 0, 0)
4. Add Rigidbody
   - Mass: 80
   - Drag: 5
   - Freeze Rotation X, Y, Z
5. Add Capsule Collider

## Step 7: Coin Prefab

1. Create a Cylinder named Coin
2. Scale: (0.3, 0.1, 0.3)
3. Create material Mat_Coin (URP Lit, gold)
4. Add Sphere Collider, Is Trigger checked
5. Make prefab in Assets/Prefabs/Coins and delete scene instance

Next: 05_Player_Controller.md