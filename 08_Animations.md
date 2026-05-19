# 08 - ANIMATIONS: Mixamo Workflow & Animator Setup

## 📋 OVERVIEW

In this section, you'll learn:
- ✅ How to use Mixamo for character animations
- ✅ Setting up Animator Controllers
- ✅ Creating animation transitions
- ✅ Blending animations based on parameters
- ✅ Common animation issues and fixes

---

## 🎬 STEP 1: MIXAMO WORKFLOW

### 1.1 Getting Characters from Mixamo

**Visit**: https://www.mixamo.com

**Steps**:
1. Click **"Characters"** (left sidebar)
2. Browse and select a character (e.g., "Xbot")
3. Click **"Download"**
4. Select format: **"FBX for Unity"**
5. Select **rigging**:
   - **Rig**: Unity Humanoid (Recommended)
   - **Skin**: With Skin (if you want skin texture)
6. Click **"Download"**

**What you get**: A `.fbx` file with bones and mesh ready for animation

---

### 1.2 Downloading Animations from Mixamo

**Important**: Animations are downloaded **separately** from characters!

**Steps to get animations**:

1. Go to Mixamo → **"Animations"** (left sidebar)
2. Search for animation (e.g., "idle")
3. Click on result (e.g., "Idle Standing")
4. Click **"Download"** (top right)
5. Settings:
   - **Format**: FBX
   - **Skin**: **OFF** (no skin needed for animations)
   - **Frames per Second (FPS)**: 30
   - **Keyframe Reduction**: Uncompressed

6. Click **"Download"**

**Repeat for these animations**:
- Idle Standing
- Running
- Attack (any kick/punch variant)
- Hit Reaction
- Death

**You'll get 5 separate `.fbx` files**

---

### 1.3 Importing to Unity

**Character Import**:
1. In Project → `Assets/Characters/Player/`
2. Drag character `.fbx` file here
3. Wait for import
4. **Select the imported character**
5. In **Inspector** → **Rig** section:
   - **Animation Type**: Humanoid
   - Click **"Configure"**
   - Check all bones are mapped (green checkmarks)
   - Click **"Done"**

**Animation Import**:
1. In Project → `Assets/Characters/Animations/`
2. Drag each animation `.fbx` file here
3. Select each one:
   - **Animation Type**: Humanoid
   - **Import Constraints**: Checked
   - Click **"Apply"**

---

## 🎨 STEP 2: ANIMATOR CONTROLLER SETUP

### 2.1 Create Animator Controller
1. In **Project** → `Assets/Characters/Animations/`
2. Right-click → **Create → Animator Controller**
3. Name: `PlayerAnimator` (or `EnemyAnimator`)

### 2.2 Open Animator Window
1. Double-click the Animator Controller
2. New tab opens showing the Animator graph
3. This is where you create animation states and transitions

---

## 🎬 STEP 3: CREATE ANIMATION STATES

### 3.1 Add Idle State
1. In **Project**, drag **Idle** animation into the Animator window
2. It appears as an orange state (meaning it's the default)
3. Rename to "Idle" if needed

### 3.2 Add Running State
1. From **Project**, drag **Running** animation into Animator
2. Appears as a blue state
3. Position it to the right of Idle

### 3.3 Add Attack State
1. Drag **Attack** animation into Animator
2. Position below Idle

### 3.4 Add Hit Reaction State
1. Drag **Hit Reaction** into Animator
2. Position below Attack

### 3.5 Add Death State
1. Drag **Death** into Animator
2. Position below Hit Reaction

---

## 🔄 STEP 4: CREATE TRANSITIONS

### 4.1 Idle → Running Transition

1. **Right-click on Idle state** → **Make Transition**
2. **Click and drag** the arrow that appears, click on **Running**
3. **Select the arrow** (transition line)
4. In **Inspector**, you'll see transition settings
5. **Click "+" under Conditions**
6. **Add Condition**:
   - **Parameter**: `isRunning` (boolean)
   - **Condition**: Equals **true**

### 4.2 Running → Idle Transition

1. Right-click on **Running** → Make Transition → to Idle
2. Select transition arrow
3. Add Condition:
   - **Parameter**: `isRunning`
   - **Condition**: Equals **false**

### 4.3 Any State → Attack

For attacking from any state:

1. Click on **"Any State"** (grey state, top)
2. Make Transition → to **Attack**
3. Add Condition:
   - **Parameter**: `attack` (Trigger type)
   - **Note**: No condition value needed for triggers

### 4.4 Attack → Idle

1. From **Attack**, make transition to **Idle**
2. **Important**: Do NOT add condition
3. Instead, check **"Has Exit Time"** checkbox
4. Set **Exit Time**: 0.9 (after 90% of attack animation)

### 4.5 Any State → Hit

1. From **Any State**, make transition to **Hit**
2. Add Condition: `hit` (Trigger)
3. Add transition from **Hit → Idle** with Exit Time 0.8

### 4.6 Any State → Death

1. From **Any State**, make transition to **Death**
2. Add Condition: `death` (Trigger)
3. **No transition from Death** (character stays dead)

---

## ⚙️ STEP 5: CREATE ANIMATION PARAMETERS

In the **Animator window**, you need to define parameters:

1. Click **"Parameters"** tab (left panel)
2. Click **"+"** button:
   - **Add Parameter**: `isRunning` (Type: Bool)
3. Click **"+"** again:
   - **Add Parameter**: `attack` (Type: Trigger)
4. Click **"+"** again:
   - **Add Parameter**: `hit` (Type: Trigger)
5. Click **"+"** again:
   - **Add Parameter**: `death` (Type: Trigger)
6. Click **"+"** again:
   - **Add Parameter**: `speed` (Type: Float) - for blending

### Visual Reference:
```
Parameters Panel:
├─ isRunning (Bool)
├─ attack (Trigger)
├─ hit (Trigger)
├─ death (Trigger)
└─ speed (Float)
```

---

## 🎮 STEP 6: ASSIGN ANIMATOR TO CHARACTER

### 6.1 Select Character in Scene
1. In **Hierarchy**, select **Player** (or Enemy)
2. In **Inspector**, find **Animator** component (should exist)

### 6.2 Assign Controller
1. In **Controller** field, drag your Animator Controller
2. Or click circle icon and search for it

### 6.3 Verify Settings
- **Avatar**: Should show the character's avatar
- **Apply Root Motion**: **UNCHECK** (we use Rigidbody)

---

## 🔧 STEP 7: TEST ANIMATIONS

### 7.1 Play Animation in Editor
1. Press **Play**
2. In **Hierarchy**, select your character
3. In **Inspector** → **Animator** component
4. You should see **Parameters** section

### 7.2 Test Parameters
While game is running:
1. Click checkbox next to `isRunning` to toggle it
2. You should see animation change to Running
3. Click `attack` trigger - should play attack animation
4. Check `hit` and `death` triggers

### 7.3 Test in Game
1. Move with WASD - should play running animation
2. Press Spacebar - should play attack animation
3. Get hit by enemy - should play hit animation

---

## 🎨 STEP 8: ANIMATION BLENDING (Advanced)

For smooth movement direction blending:

### 8.1 Add Blend Tree (Optional)
Some games blend animations based on direction:

1. In Animator, right-click → **Create State → New Blend Tree**
2. Name: `MovementBlend`
3. Double-click to open it
4. Add these animations as child motions:
   - Run Forward
   - Run Backward
   - Run Strafe Left
   - Run Strafe Right
5. Use parameters: `moveX` and `moveZ` for blending

**Note**: This is advanced - the simple boolean approach works fine for beginners.

---

## 🐛 STEP 9: COMMON ANIMATION ISSUES & FIXES

### Problem: Animation doesn't play

**Causes**:
- Animator Controller not assigned
- Parameter name mismatch (capitalization matters!)
- Animation state not connected with transition

**Fix**:
1. Double-check controller is assigned in Inspector
2. Print debug: `Debug.Log("Setting isRunning: " + value);`
3. Verify parameter names in code match Animator

### Problem: Character looks stiff/T-pose

**Cause**: `Apply Root Motion` is enabled (character bones override Rigidbody movement)

**Fix**:
1. Select character
2. In **Animator** component
3. **UNCHECK** "Apply Root Motion"

### Problem: Animation cuts off too early

**Cause**: Exit Time is too short or transition is too quick

**Fix**:
1. In Animator, select transition
2. Increase **Exit Time** (e.g., 0.95 = 95% complete)
3. Decrease **Transition Duration** (e.g., 0.1 seconds)

### Problem: Multiple animations play at same time

**Cause**: Transitions not set up correctly (overlapping conditions)

**Fix**:
1. Check all transitions have clear conditions
2. Make sure triggers only fire once per action
3. Add "Cannot Transition to Self" check

---

## 📊 ANIMATOR PARAMETER REFERENCE

| Parameter | Type | Used For | Set By |
|-----------|------|----------|--------|
| `isRunning` | Bool | Idle ↔ Running | PlayerController.Update() |
| `speed` | Float | Animation blending | PlayerController.ApplyMovement() |
| `attack` | Trigger | Play attack | PlayerController.PerformAttack() |
| `hit` | Trigger | Play hit reaction | PlayerHealth.TakeDamage() |
| `death` | Trigger | Play death anim | PlayerHealth.Die() |

---

## 📝 CODE EXAMPLE

Here's how scripts set animation parameters:

```csharp
// In PlayerController.cs
void UpdateAnimation()
{
    if (animator != null)
    {
        animator.SetBool("isRunning", movement.magnitude > 0.1f);
        animator.SetFloat("speed", movement.magnitude);
    }
}

void PerformAttack()
{
    if (animator != null)
    {
        animator.SetTrigger("attack");  // Trigger fires once
    }
}

// In PlayerHealth.cs
public void TakeDamage(float damage)
{
    if (animator != null)
    {
        animator.SetTrigger("hit");
    }
}
```

---

## ✅ ANIMATION CHECKLIST

- ✅ Character downloaded from Mixamo
- ✅ 5 animations downloaded from Mixamo
- ✅ All animations imported to Unity
- ✅ Animator Controller created
- ✅ All animation states added
- ✅ Transitions created with conditions
- ✅ Parameters defined
- ✅ Controller assigned to character
- ✅ Test animations working in game
- ✅ "Apply Root Motion" unchecked

---

## 🎬 ANIMATION PREVIEW

To preview animations without playing:
1. Select animation file in Project
2. In **Inspector** at bottom, click **"Play"**
3. You'll see animation preview below

---

## 💡 PRO TIPS

1. **Loop animations**: 
   - Idle, Running, Hit should loop
   - Attack, Death should NOT loop

2. **To check if looping**:
   - Select animation
   - In Inspector → Check "Loop Time" is enabled/disabled appropriately

3. **Animation speed**:
   - Can adjust in Animator transition (playback speed)
   - Speeds up or slows down animation

4. **Mixamo Note**: 
   - Always download animations WITHOUT skin
   - Only character needs skin
   - Saves file size

---

## 📝 NEXT STEPS

1. Go to `09_Effects_and_Visuals.md` - Add particles and visual effects
2. Then `10_Coroutines.md` - Understand coroutine patterns used

---

**Your animations are now fully set up and polished!** 🎬
