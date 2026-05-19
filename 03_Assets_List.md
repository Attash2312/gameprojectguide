# 03 - Assets List: Unity Asset Store + Mixamo Only

This project uses assets from the Unity Asset Store and Mixamo. Avoid unclear licenses and only import what you will use.

## Required Asset Store Imports

1) AllSky Free Skybox Set
- Link: https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014
- Use one skybox material for requirement #9

2) Terrain Sample Asset Pack (optional textures)
- Link: https://assetstore.unity.com/packages/tools/terrain/terrain-sample-asset-pack-145808
- Optional. You can also use simple URP materials.

Import steps:
1. Open the Asset Store in Unity
2. Add the asset to My Assets
3. Import into your project
4. Move needed files into Assets/Skyboxes or Assets/Textures

## Mixamo Characters and Animations (Requirement #6)

Characters:
- Player: Xbot (or any humanoid)
- Enemies: Mutant or Zombie

Animations (download without skin):
- Idle
- Run
- Attack
- Hit Reaction
- Death

Mixamo download settings:
- Format: FBX for Unity
- Skin: Without Skin for animations
- FPS: 30
- Keyframe Reduction: None

Import steps:
1. Characters into Assets/Characters/Player and Assets/Characters/Enemies
2. Animations into Assets/Characters/Animations
3. Set Rig type to Humanoid and Apply

## Coins and Props

Use simple primitives to keep the game light:
- Coin: Cylinder or Cube
- Arena walls: Cubes
- Ground: Large cube or plane

## Particle Effects

Use Unity Particle System (no external assets). Effects built in 09_Effects_and_Visuals.md:
- Hit particle
- Coin collect particle
- Death particle

## Checklist

- AllSky skybox imported from Asset Store
- Mixamo character imported
- Mixamo animations imported
- Optional textures imported
- No unused assets left in project

Next: 04_Scene_Design.md