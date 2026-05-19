# 12 - BUILD AND APK: Android Deployment

## 📋 OVERVIEW

In this section, you'll learn:
- ✅ Build settings configuration
- ✅ Android platform setup
- ✅ Generating APK file
- ✅ Testing on device/emulator
- ✅ Troubleshooting common issues

---

## ⚠️ PREREQUISITES

Before building, ensure:
- ✅ Project tested and working on Windows (desktop build)
- ✅ All scripts without errors
- ✅ Game is stable and playable
- ✅ Android SDK tools installed (from setup)

---

## 🎮 STEP 1: CONFIGURE BUILD SETTINGS

### 1.1 Open Build Settings
1. Click **"File"** menu (top)
2. Select **"Build Settings"** (or press **Ctrl + Shift + B**)

### 1.2 Add Scene to Build
In the **"Scenes In Build"** section:
1. Click **"Add Open Scenes"**
2. You should see `Assets/_Scenes/MainGame.unity` listed

**If not listed**:
1. Open your scene first (**double-click MainGame.unity**)
2. Then in Build Settings, click "Add Open Scenes"

### 1.3 Select Android Platform
1. In **"Platform"** list (left side), select **"Android"**
2. Click **"Switch Platform"**
3. Wait 5-15 minutes for compilation

You should see **"Android"** is now bold in the list.

---

## 🔧 STEP 2: ANDROID PLAYER SETTINGS

### 2.1 Access Player Settings
In **Build Settings** window:
1. Click **"Player Settings..."** button (bottom right)
2. **Inspector** panel opens with Player Settings

### 2.2 Basic Settings

**Company Name**:
- Set to your name or studio name
- Example: "MyGames"

**Product Name**:
- Set to: `SurvivorArena`

**Default Icon**:
- Leave as default or set custom

### 2.3 Minimum API Level

In **Inspector** → **Android** section:

**Target API Level**:
- Set to **API Level 31** or higher
- (Bottom of Android version list)

**Minimum API Level**:
- Set to **API Level 24**
- (Android 7.0 - ensures compatibility)

### 2.4 Package Name (Important!)

This is your unique app identifier:

In **Inspector** → **Other Settings**:

**Package Name**:
- Format: `com.CompanyName.GameName`
- Example: `com.myname.survivorarena`
- **IMPORTANT**: Use lowercase and no spaces

### 2.5 Screen Orientation

In **Inspector** → **Resolution and Presentation**:

**Default Orientation**:
- Select **"Landscape"** (recommended for this game)
- or **"Portrait"** if you prefer

**Supported Orientations**:
- Check both if you want both orientations supported

---

## 🔐 STEP 3: GENERATE KEYSTORE (Security)

This signs your APK so it's trusted.

### 3.1 Create Keystore

In **Build Settings** → **Player Settings**:

**Publishing Settings** section (scroll down):

1. Under **Keystore Manager**:
   - Click **"Keystore Manager"** button

2. In window that opens:
   - Click **"Create New"** button

3. Fill in:
   - **Keystore Name**: `survivor.keystore`
   - **Save Location**: Choose where to save
   - **Password**: `123456789` (remember this!)
   - **Confirm**: `123456789`

4. Click **"Create"**

### 3.2 Create Key Alias

Back in Publishing Settings:

1. **Key Alias**: Click dropdown → **"Create New"**

2. Fill in:
   - **Alias**: `survivor_key`
   - **Password**: `123456789`
   - **Validity**: 10000 (years)
   - **Full Name**: Your Name
   - **Organization**: Your Company
   - **Country**: US (or your country)

3. Click **"Create"**

### 3.3 Assign Key Alias

1. Back in **Publishing Settings**
2. **Key Alias**: Select `survivor_key`
3. **Key Password**: Enter `123456789`

---

## 📦 STEP 4: BUILD APK

### 4.1 Build Settings Summary

Before building, check:

| Setting | Value |
|---------|-------|
| Platform | Android ✓ |
| Scene Added | MainGame.unity ✓ |
| Target API | 31+ ✓ |
| Minimum API | 24 ✓ |
| Package Name | com.yourname.survivorarena ✓ |
| Keystore | Created ✓ |

### 4.2 Generate APK

In **Build Settings**:

1. Click **"Build"** button (bottom right)
2. File dialog opens
3. **File name**: `SurvivorArena` (or your choice)
4. **Save Location**: Choose folder (Desktop recommended)
5. Click **"Save"**

**Wait 5-10 minutes** for build process.

### 4.3 Build Successful?

When complete, you'll see:
- Progress bar reaches 100%
- Message appears: "Build complete"
- APK file appears in your save location

**If error appears**: See "Troubleshooting" below

---

## ✅ STEP 5: VERIFY APK

### 5.1 Locate Your APK

Navigate to the folder where you saved it.

You should see: `SurvivorArena.apk` (or your chosen name)

**File size** should be:
- Typical: 100-300 MB
- If < 50 MB: Something may be wrong
- If > 500 MB: Contains too much

### 5.2 Check File Properties

1. Right-click APK file
2. Select **"Properties"**
3. Verify:
   - **Size**: Reasonable (100-300 MB)
   - **Modified**: Today's date
   - **Type**: Application

---

## 📱 STEP 6: TEST ON ANDROID DEVICE

### 6.1 Enable Developer Mode (Phone)

**On Your Android Phone**:
1. Go to **Settings → About Phone**
2. Find **"Build Number"**
3. Tap it **7 times** rapidly
4. Message appears: "Developer mode enabled"

### 6.2 Enable USB Debugging

1. Go to **Settings → Developer Options**
2. Find **"USB Debugging"**
3. Turn it **ON**

### 6.3 Connect Phone to PC

1. Connect phone via USB cable
2. On phone: Choose **"Allow"** when asked
3. PC should recognize device

### 6.4 Install APK

**Option 1: Drag and Drop**:
1. Connect phone
2. In Windows Explorer, navigate to APK file
3. Drag onto phone storage

**Option 2: Using ADB (Command Line)**:
1. Open PowerShell in APK folder
2. Type: `adb install SurvivorArena.apk`
3. Wait for completion

**Option 3: Use File Manager**:
1. Copy APK to phone via USB
2. Open file manager on phone
3. Locate APK file
4. Tap to install

### 6.5 Test Game

1. Find app icon on home screen
2. Tap to launch
3. Test gameplay:
   - WASD keyboard (if connected)
   - Touch controls if available
   - Verify audio works
   - Check performance
   - Play for 1-2 minutes

---

## 🖥️ STEP 7: TEST ON ANDROID EMULATOR (Alternative)

If you don't have a phone:

### 7.1 Install Android Emulator

1. In **Unity Hub** → **Installs** (left sidebar)
2. Select your Unity version → **"Add Modules"**
3. Check **"Android Emulator"**
4. Install

### 7.2 Launch Emulator

1. In Unity: **"Window"** → **"Android Device Bridge"** → **"Device Manager"**
2. Click **"Create New"** 
3. Choose device type (Pixel 4, etc)
4. Click **"Launch"** (takes 1-2 minutes)

### 7.3 Deploy to Emulator

1. In **Build Settings**: Ensure **"Android"** selected
2. Click **"Build and Run"**
3. Game will build and launch on emulator
4. Test gameplay

---

## 🐛 TROUBLESHOOTING BUILD ERRORS

### Error: "Unable to find target SDK"

**Solution**:
1. Open **Build Settings** → **Player Settings**
2. **Target API Level**: Set to **31** or **32**
3. Lower values may not have SDK installed

### Error: "Android SDK not found"

**Solution**:
1. In **Unity Hub** → **Installs** (left)
2. Click your Unity version
3. Click **"Add Modules"**
4. Check **"Android Build Support"**
5. Check **"Android SDK & NDK Tools"**
6. Install

### Error: "APK too large" or "Out of memory"

**Solution**:
1. Check you're not building in Debug mode
2. Build in **Release** mode
3. Remove unnecessary assets

### Error: "Certificate expired"

**Solution**:
1. Go to **Build Settings** → **Player Settings**
2. Delete old keystore
3. Create new keystore (see Step 3)

### Game crashes immediately on launch

**Possible causes**:
1. **Null reference error**: Check all scripts for unassigned references
2. **Missing scene**: Verify MainGame scene is in Build Settings
3. **Incompatible API**: Try higher API level

**Debug**:
1. Connect phone with USB
2. Use **Logcat** to see error messages
3. From **Android Device Bridge**

---

## 📊 APK SIZE OPTIMIZATION

### Reduce APK Size:

1. **Remove unused assets**:
   - Delete unused models, textures, sounds
   - In Project → Search unused assets

2. **Compress textures**:
   - Select texture → Inspector
   - **Max Size**: 1024 (instead of 2048)
   - **Compression**: Appropriate format

3. **Disable unused plugins**:
   - **File** → **Build Settings** → **Player Settings**
   - **XR Plug-in Management**: Disable if not needed

4. **Use Addressable Assets** (advanced):
   - Stream assets on demand
   - Not needed for small game

---

## ✅ PRE-SUBMISSION CHECKLIST

Before submitting APK for grading:

- ✅ APK file created successfully
- ✅ File size reasonable (100-300 MB)
- ✅ Game runs without crashing
- ✅ All controls work (keyboard/touch)
- ✅ Audio plays (if included)
- ✅ Graphics look good
- ✅ FPS is stable (60 FPS preferred)
- ✅ No console errors
- ✅ Gameplay lasts at least 2 minutes
- ✅ Score/UI displays correctly

---

## 📦 STEP 8: DISTRIBUTING APK

### Where to Send:

Depending on your assignment:

1. **Email to Professor**:
   - Attach APK file directly
   - Include device requirements in email

2. **Upload to Google Play Store** (optional):
   - Create Google Play Developer Account ($25 one-time)
   - Fill in store listing
   - Upload APK
   - Wait 2-3 hours for review
   - App goes live!

3. **Share via Cloud**:
   - Upload to Google Drive
   - Share link in submission

### Package for Submission:

Create a folder with:
```
SurvivorArena_Submission/
├── SurvivorArena.apk  (the built game)
├── README.txt         (instructions)
├── REQUIREMENTS.txt   (list of concepts used)
└── CONTROLS.txt       (how to play)
```

---

## 📝 SAMPLE README.txt

```
=== SURVIVOR ARENA ===
A 3D survival game built with Unity

INSTALLATION:
1. Transfer SurvivorArena.apk to Android phone
2. Enable "Unknown Sources" in Settings
3. Open file manager and tap APK to install
4. Find app icon and launch

SYSTEM REQUIREMENTS:
- Android 7.0 (API 24) or higher
- 300 MB storage space
- 1 GB RAM minimum

HOW TO PLAY:
- WASD Keys: Move character (if using keyboard)
- Touch Screen: Drag to move (mobile)
- Spacebar/Tap: Attack enemies
- Collect coins for points
- Survive as long as possible
- Defeat enemies for 100 points each

FEATURES INCLUDED:
✓ NavMesh AI enemies with chase behavior
✓ Random enemy spawning
✓ Coin collection system
✓ Wave difficulty progression
✓ Responsive touch controls
✓ Beautiful particle effects
✓ Animated characters (Mixamo)
✓ Responsive UI with anchors
✓ Raycasting for attacks
✓ Physics-based movement
✓ Coroutine-based spawning
✓ Full 3D graphics

TROUBLESHOOTING:
- Game won't install: Enable "Unknown Sources" in developer settings
- Game crashes: Try force close and relaunch
- Performance issues: Lower device brightness/close background apps

Enjoy!
```

---

## 🎉 FINAL CHECKLIST

- ✅ Android platform configured
- ✅ Keystore created
- ✅ APK built successfully
- ✅ APK tested on device/emulator
- ✅ Game is playable and stable
- ✅ All controls responsive
- ✅ No critical errors
- ✅ Ready for submission

---

## 📝 NEXT STEP

Go to `13_Final_Project_Structure.md` - Package everything for submission

---

**Your game is now ready for Android!** 📱🎮
