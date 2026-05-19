# 02 - PROJECT SETUP: Complete Installation & Configuration

## 📋 SYSTEM REQUIREMENTS

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| OS | Windows 10 | Windows 11 |
| RAM | 4 GB | 8 GB |
| Storage | 10 GB Free | 20 GB Free |
| Graphics | Intel HD 4000 | NVIDIA GTX 1050+ |
| Processor | i5-3rd Gen | i7-8th Gen+ |

---

## 🔧 STEP 1: INSTALL UNITY HUB

### 1.1 Download Unity Hub
- Go to: https://unity.com/download
- Click **"Download Hub"** button
- Download **Unity Hub** (latest version)

### 1.2 Install Unity Hub
1. Run the downloaded `.exe` file
2. Follow the installation wizard
3. Complete the installation
4. Launch **Unity Hub**

---

## 🎮 STEP 2: INSTALL UNITY EDITOR

### 2.1 Open Unity Hub
1. Click **"Installs"** in left sidebar
2. Click **"Install Editor"** button (top right)

### 2.2 Select Unity Version
1. Select **Unity 2022 LTS** (Long Term Support)
   - **IMPORTANT**: Use 2022 LTS for best compatibility
   - Version: **2022.3.x LTS** (latest in 2022 series)

### 2.3 Select Installation Modules
When prompted to install modules, ensure these are checked:
- ✅ **Editor**
- ✅ **Windows Build Support (IL2CPP)**
- ✅ **Android Build Support**
- ✅ **Android SDK & NDK Tools**
- ✅ **OpenJDK** (for Android)

Click **"Install"** and wait (5-15 minutes)

### 2.4 Verify Installation
Once complete:
- You should see **"Unity 2022.3.x"** in the Installs list
- Status should show **"Ready to use"**

---

## 📁 STEP 3: CREATE NEW PROJECT

### 3.1 Create Project in Hub
1. In **Unity Hub**, click **"Projects"** (left sidebar)
2. Click **"New Project"** (top right)
3. Select **2022 LTS** as the Unity version
4. Choose template: **"3D (Built-in Render Pipeline)"**
   - **NOT URP** - we'll use simpler Built-in
5. Set project name: `SurvivorArena`
6. Choose location: `C:\Users\Lenovo\Documents\vs code\gameguide\` or any preferred path
7. Click **"Create Project"**

### 3.2 Wait for Project to Load
- Unity Editor will open
- First load takes 2-3 minutes
- You'll see the default scene with grid and camera

---

## 📁 STEP 4: ORGANIZE FOLDER STRUCTURE

### 4.1 Create Asset Folders
In the **Project window** (bottom left), create these folders under **Assets/**:

```
Assets/
├── _Scenes/                    (Store all scenes)
├── Characters/                 (Mixamo characters)
│   ├── Player/
│   ├── Enemies/
│   └── Animations/
├── Materials/                  (All materials)
│   ├── Player/
│   ├── Enemies/
│   └── Environment/
├── Textures/                   (Texture files)
├── Prefabs/                    (Reusable game objects)
│   ├── Enemies/
│   ├── Coins/
│   ├── Particles/
│   └── UI/
├── Scripts/                    (All C# scripts)
│   ├── Player/
│   ├── Enemy/
│   ├── Managers/
│   ├── UI/
│   └── Utilities/
├── Skyboxes/                   (Skybox materials)
├── Particle Systems/           (Particle prefabs)
└── Audio/                      (Sound files - for future)
```

### 4.2 Create Folder Structure Steps
1. In **Project** window, right-click on **Assets** folder
2. Select **Create > Folder**
3. Name it `_Scenes`
4. Repeat for all folders listed above

---

## 🎬 STEP 5: CREATE MAIN SCENE

### 5.1 Create New Scene
1. In **Project** window, navigate to `Assets/_Scenes/`
2. Right-click → **Create > Scene**
3. Name it: `MainGame`
4. Double-click to open

### 5.2 Delete Default Objects
In the **Hierarchy** window (top left), you'll see:
- ✅ Keep: **Main Camera**
- ❌ Delete: **Light** (we'll add our own)
- ❌ Delete: **Directional Light** (if exists)

**To delete**: Right-click object → **Delete**

### 5.3 Save Scene
Press **Ctrl + S** to save

---

## 🎨 STEP 6: UNITY EDITOR SETTINGS

### 6.1 Adjust Layout for Comfort
1. Click **"Window"** menu (top menu bar)
2. Select **"Layouts"** → **"Wide"** (or your preference)

### 6.2 Configure Game View Resolution
1. In the **Game** window tab (top of editor)
2. Click **"Free Aspect"** dropdown (top right of Game view)
3. Select **"16:9"** for desktop testing

### 6.3 Enable Dark Mode (Optional)
1. Click **"Edit"** menu
2. Select **"Preferences"** (or **"Settings"** on Mac)
3. Go to **"UI Theme"**
4. Choose **"Dark"**

---

## ⚙️ STEP 7: BUILD SETTINGS CONFIGURATION

### 7.1 Add Scene to Build
1. Click **"File"** menu → **"Build Settings"**
2. In the **"Scenes In Build"** section:
   - Click **"Add Open Scenes"**
   - You should see `Assets/_Scenes/MainGame.unity` listed

### 7.2 Switch to Android Platform (Later)
**IMPORTANT**: Don't switch yet - we'll do this after development
- Build Settings window → click **"Android"** → **"Switch Platform"**
- This will take 5-10 minutes

### 7.3 Player Settings
1. In **Build Settings**, click **"Player Settings..."** button
2. In Inspector panel:
   - **Product Name**: `Survivor Arena`
   - **Default Icon**: Leave default
   - **Resolution and Presentation**:
     - Default Orientation: **Portrait** (for mobile)
     - Width: **1080**
     - Height: **1920**

---

## 📦 STEP 8: VERIFY PROJECT IS READY

### Checklist
- ✅ Unity 2022 LTS installed
- ✅ Project created at `SurvivorArena`
- ✅ Folder structure organized
- ✅ Main scene created and saved
- ✅ Build settings configured
- ✅ Can see Main Camera in Hierarchy
- ✅ Can see empty grid in Scene view

### Quick Test
1. Press **Play** button (top center of editor)
2. Game window should show blue screen (empty scene)
3. Press **Play** again to stop

**If you see this → Setup is complete!**

---

## ⚠️ COMMON ISSUES & FIXES

| Problem | Solution |
|---------|----------|
| Unity won't start | Restart computer, check RAM |
| Scene looks black | Add a light (see Step 4 in `04_Scene_Design.md`) |
| Project very slow | Close Chrome/Discord, 4GB RAM minimum |
| Can't find Build Settings | Use Ctrl + Shift + B shortcut |
| Android build not visible | Install Android Build Support from Hub |

---

## 📝 NEXT STEPS

Once this setup is complete:
1. Go to `03_Assets_List.md` to download free assets
2. Return to `04_Scene_Design.md` to build your scene
3. Then follow other files in order

---

**Everything should take 20-30 minutes total. Don't rush - ensure all steps are completed before moving forward!**
