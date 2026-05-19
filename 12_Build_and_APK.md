# 12 - Build and APK (URP)

## Prerequisites

- Project runs without errors
- Android Build Support installed in Unity Hub

## Step 1: Build Settings

1. File > Build Settings
2. Add MainGame scene
3. Switch platform to Android

## Step 2: Player Settings

1. Player Settings > Other Settings
2. Package Name: com.yourname.zombiearena
3. Min API: 24
4. Target API: latest installed

## Step 3: Orientation

Set Landscape or Portrait, but keep consistent with your UI layout.

## Step 4: Build APK

1. Build Settings > Build
2. Save APK
3. Install on device and test

## APK Size Tips

- Delete unused assets
- Limit texture size to 1024
- Avoid large audio files

Next: 13_Final_Project_Structure.md