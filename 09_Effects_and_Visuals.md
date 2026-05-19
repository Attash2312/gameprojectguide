# 09 - EFFECTS AND VISUALS: Particles, Skybox & Polish

## 📋 OVERVIEW

In this section, you'll create:
- ✅ Particle effects (hit, coin collect, death)
- ✅ Skybox configuration
- ✅ Material improvements
- ✅ Visual feedback systems
- ✅ Performance optimization

---

## ✨ STEP 1: PARTICLE SYSTEM BASICS

### 1.1 Create a Simple Hit Particle

1. In **Hierarchy**, right-click → **Create Empty**
2. Name: `ParticleFX_Hit`
3. **Add Component** → **Particle System**

### 1.2 Configure Hit Particle

In **Inspector**, configure the Particle System:

**General**:
- **Duration**: 0.5 (seconds)
- **Looping**: Unchecked
- **Prewarm**: Unchecked

**Emission**:
- **Rate over Time**: 20 (particles per second)
- **Rate over Distance**: 0

**Shape**:
- **Shape**: Sphere
- **Radius**: 0.3

**Size over Lifetime**:
1. Click the **"Size over Lifetime"** checkbox
2. In the curve, make particles shrink from start to end

**Color over Lifetime**:
1. Click the **"Color over Lifetime"** checkbox
2. Start with red/orange (255, 100, 0)
3. End with transparent

**Renderer**:
- **Material**: You can use default or set to a particle material

### 1.3 Save as Prefab
1. Drag `ParticleFX_Hit` into `Assets/Particle Systems/`
2. Delete from Hierarchy
3. Now you have reusable particle prefab

---

## ✨ STEP 2: COIN COLLECTION PARTICLE

### 2.1 Create Coin Particle
1. In Hierarchy, right-click → **Create Empty**
2. Name: `ParticleFX_CoinCollect`
3. **Add Component** → **Particle System**

### 2.2 Configure
**General**:
- **Duration**: 0.8
- **Looping**: Unchecked

**Emission**:
- **Rate over Time**: 30

**Shape**:
- **Shape**: Sphere
- **Radius**: 0.5

**Color over Lifetime**:
- Start: Yellow (255, 215, 0)
- End: Transparent white

**Velocity over Lifetime** (Optional):
- Add upward velocity to make particles float up

**Size over Lifetime**:
- Start small, shrink to nothing

### 2.3 Save as Prefab
Drag to `Assets/Particle Systems/`

---

## 💥 STEP 3: DEATH/EXPLOSION PARTICLE

### 3.1 Create Death Particle
1. In Hierarchy → Create Empty: `ParticleFX_Death`
2. **Add Component** → **Particle System**

### 3.2 Configure for Death

**General**:
- **Duration**: 1.5 (longer effect)
- **Looping**: Unchecked

**Emission**:
- **Rate over Time**: 50 (lots of particles)

**Shape**:
- **Shape**: Sphere
- **Radius**: 1

**Velocity over Lifetime**:
- Add outward velocity for explosion effect
- **X Curve**: Random between -2 to 2
- **Y Curve**: Random between 0 to 3 (up)
- **Z Curve**: Random between -2 to 2

**Color over Lifetime**:
- Start: Blue/white (200, 200, 255)
- End: Transparent

**Size over Lifetime**:
- Particles shrink quickly

### 3.3 Save as Prefab
Drag to `Assets/Particle Systems/`

---

## 🌅 STEP 4: SKYBOX CONFIGURATION

### 4.1 Already Imported Skybox
From `03_Assets_List.md`, you should have Allsky skybox imported.

### 4.2 Verify Skybox Material
1. In **Project**, navigate to Allsky folder (or wherever you imported it)
2. Find skybox materials (usually `.mat` files)
3. Select one (e.g., `AllSky_Dusk.mat`)
4. In **Inspector**, verify it shows as Skybox material

### 4.3 Apply to Scene

**Method 1: Via Camera**:
1. Select **Main Camera** in Hierarchy
2. **Add Component** → Search "Sky and Fog"
3. In **Skybox Material**, assign your skybox
4. Set **Intensity**: 1.0

**Method 2: Via Lighting**:
1. **Window** → **Rendering** → **Lighting**
2. Click **"Environment"** tab
3. **Skybox Material**: Drag your skybox here
4. **Intensity Multiplier**: 1.0

### 4.4 Test Skybox
Press Play - you should see nice sky instead of plain blue

---

## 🎨 STEP 5: IMPROVE MATERIALS

### 5.1 Create Metallic Materials

**For Coins** (already done):
- Material: Mat_Coin
- Color: Gold (255, 215, 0)
- Metallic: 0.8
- Smoothness: 0.9

**For Enemy**:
1. Create material: `Mat_Enemy`
2. Color: Red (200, 50, 50)
3. Metallic: 0.2
4. Smoothness: 0.5
5. Apply to enemy models

**For Ground**:
1. Create material: `Mat_Ground`
2. Color: Grass green (34, 139, 34)
3. Metallic: 0
4. Smoothness: 0.6

### 5.2 Assign Materials
1. Select object in Hierarchy
2. In **Mesh Renderer** component
3. Drag material into **Materials** array

---

## 💡 STEP 6: LIGHTING & SHADOWS

### 6.1 Adjust Main Light
1. Select **Light_Main** (Directional Light)
2. In **Inspector**:
   - **Intensity**: 1.3
   - **Color**: Slightly warm white (255, 240, 220)
   - **Shadow Type**: Hard Shadows (or Soft for better quality)

### 6.2 Add Shadow Settings
1. Still on **Light_Main**
2. Scroll down to **Shadows**:
   - **Shadow Resolution**: High
   - **Shadow Cascades**: 2 (for better quality)

### 6.3 Ambient Light
1. **Window** → **Rendering** → **Lighting**
2. **Environment** section:
   - **Ambient Color**: Light gray (200, 200, 200)
   - **Ambient Intensity**: 0.6

---

## 🎬 STEP 7: BLOOD/HIT EFFECT

### 7.1 Create Blood Particle
1. Create Empty: `ParticleFX_Blood`
2. **Add Component** → **Particle System**

**Configure**:
- **Duration**: 0.3 (quick effect)
- **Emission**: Rate = 50
- **Color over Lifetime**: Dark red (100, 0, 0) → Transparent
- **Size over Lifetime**: Shrink to nothing
- **Max Particles**: 100

### 7.2 Save as Prefab
Drag to `Assets/Particle Systems/ParticleFX_Blood`

### 7.3 Assign to PlayerHealth
1. Select **Player** in Hierarchy
2. In **PlayerHealth.cs** Inspector:
   - **Hit Particle**: Drag ParticleFX_Blood prefab

---

## ⚡ STEP 8: VISUAL FEEDBACK IMPROVEMENTS

### 8.1 Screen Flash on Damage

Add this to `PlayerHealth.cs`:

```csharp
using UnityEngine;
using UnityEngine.UI;

public class PlayerHealth : MonoBehaviour
{
    // ... existing code ...
    
    [Header("Feedback")]
    public Image damageFlash;  // Assign red image for flash
    private float flashDuration = 0.2f;

    public void TakeDamage(float damage)
    {
        if (isDead)
            return;

        currentHealth -= damage;
        
        // Screen flash effect
        StartCoroutine(DamageFlash());

        // ... rest of code ...
    }

    System.Collections.IEnumerator DamageFlash()
    {
        if (damageFlash != null)
        {
            damageFlash.color = new Color(1, 0, 0, 0.5f);
            yield return new WaitForSeconds(flashDuration);
            damageFlash.color = new Color(1, 0, 0, 0);
        }
    }
}
```

### 8.2 Create Flash Image
1. In Canvas → Create **UI → Image**
2. Name: `DamageFlash`
3. Set to full screen (anchor stretch)
4. Color: Red with transparency
5. Disable at start (in Inspector)

---

## 🎮 STEP 9: PERFORMANCE OPTIMIZATION

### 9.1 Disable Expensive Features
In **Hierarchy**:
1. Select **Main Camera**
2. In **Camera** component:
   - **Render Scale**: 0.9 (slightly lower resolution)
   - **MSAA**: 2x (instead of 4x)

### 9.2 Limit Particles
In particle systems:
- Set **Max Particles** appropriately (e.g., 100)
- Keeps memory usage down

### 9.3 Use Object Pooling (Optional)
Instead of creating/destroying particles:
```csharp
// Don't do this every frame:
Instantiate(particle, position, Quaternion.identity);
Destroy(particle, 2f);

// Better: Reuse particles via pooling
// (Advanced - optional for this project)
```

---

## ✅ COMPLETION CHECKLIST

- ✅ Hit particle created and prefab saved
- ✅ Coin collect particle created
- ✅ Death explosion particle created
- ✅ Blood particle created
- ✅ Skybox imported and applied
- ✅ Materials improved (gold coins, grass ground, red enemies)
- ✅ Lighting configured with shadows
- ✅ Ambient lighting set
- ✅ Damage flash effect added
- ✅ Performance optimized

---

## 🎨 VISUAL HIERARCHY SUMMARY

```
Scene with Effects:
├─ Directional Light (creates shadows)
├─ Skybox (background)
├─ Arena_Ground (grass green material)
├─ Walls (brown material)
├─ Player
│  └─ Particle Effects (blood, hit)
├─ Enemies
│  └─ Particle Effects (red, hits)
├─ Coins (gold, shiny)
│  └─ Collection Particle (yellow sparkles)
└─ UI Canvas
   └─ Damage Flash Image
```

---

## 🎨 COLOR REFERENCE

| Object | Color | RGB | Purpose |
|--------|-------|-----|---------|
| Ground | Grass Green | (34, 139, 34) | Base terrain |
| Walls | Brown | (139, 69, 19) | Boundaries |
| Player | Blue Tint | (100, 150, 255) | Friendly |
| Enemies | Red | (200, 50, 50) | Hostile |
| Coins | Gold | (255, 215, 0) | Collectibles |
| Hit FX | Red | (255, 100, 0) | Damage |
| Coin FX | Yellow | (255, 215, 0) | Collection |

---

## 📝 NEXT STEPS

1. Go to `10_Coroutines.md` - Understand coroutine patterns
2. Then `11_UI_Design.md` - Responsive UI setup
3. Then `12_Build_and_APK.md` - Build for Android

---

## 🎬 FINAL VISUAL CHECK

When complete, your game should look like:
- ✨ Beautiful skybox overhead
- 🌿 Green grass ground with good lighting
- 💥 Particles burst when enemies die
- ✨ Coins sparkle when collected
- 🩸 Blood effect when player takes damage
- ⚡ Screen flashes red on damage
- 🎮 Polished, professional appearance

---

**Your game now looks visually impressive!** 🎨
