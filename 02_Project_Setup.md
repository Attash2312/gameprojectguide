# 02 - Project Setup: URP Alignment (No Installation)

This guide assumes you already created a URP project. We will align folders, scene, and settings for this game.

## Step 1: Create Folder Structure

In the Project window under Assets, create:

Assets/
  _Scenes
  Characters/
    Player
    Enemies
    Animations
  Materials/
    Player
    Enemies
    Environment
  Textures
  Prefabs/
    Enemies
    Coins
    Particles
    UI
  Scripts/
    Player
    Enemy
    Managers
    UI
    Utilities
  Skyboxes
  Particle Systems
  Audio

## Step 2: Create Main Scene

1. Go to Assets/_Scenes
2. Create a scene named MainGame
3. Open it and save

## Step 3: URP Project Settings

1. Edit > Project Settings > Player
2. Set Active Input Handling to Input Manager (Old)
3. Color Space: Linear
4. Disable HDR if you are targeting low-end devices

## Step 4: Build Settings

1. File > Build Settings
2. Add MainGame scene to Scenes In Build
3. Leave platform as Windows for now

## Step 5: Quick Sanity Check

1. Press Play
2. Confirm the scene runs without errors

Next: 03_Assets_List.md