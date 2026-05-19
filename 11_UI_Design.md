# 11 - UI DESIGN: Responsive UI with Anchors

## 📋 OVERVIEW

In this section, you'll create:
- ✅ Responsive Canvas layout
- ✅ Anchor-based UI positioning
- ✅ HUD elements (score, timer, wave)
- ✅ Game Over screen
- ✅ Mobile-friendly buttons

---

## 🎯 UNDERSTANDING ANCHORS

**Anchors** determine where UI elements attach to the screen. They're critical for **responsive design**.

### Anchor Positions:

```
Top-Left ─────────── Top-Center ─────────── Top-Right
   │                     │                      │
   │                     │                      │
Left-Center ─────── Stretch Center ──────── Right-Center
   │                     │                      │
   │                     │                      │
Bottom-Left ──── Bottom-Center ──────── Bottom-Right
```

---

## 📐 STEP 1: CANVAS SETUP

### 1.1 Create Canvas
1. In **Hierarchy**, right-click → **UI → Canvas**
2. Name: `HUD_Canvas`

### 1.2 Configure Canvas
Select **HUD_Canvas**:

In **Inspector** → **Canvas** component:
- **Render Mode**: Screen Space - Overlay (UI appears on top)
- **Sort Order**: 100 (draw on top)

In **Inspector** → **Canvas Scaler** component:
- **UI Scale Mode**: Scale with Screen Size
- **Reference Resolution**: X=1920, Y=1080

This makes UI scale proportionally on all devices.

### 1.3 Canvas Settings
Select **HUD_Canvas** → **Inspector**:

**Canvas - Scaler** section:
- **Dynamic Pixels Per Unit**: 1
- **Reference Pixels Per Unit**: 100

---

## 🎮 STEP 2: CREATE HUD ELEMENTS

### 2.1 Score Text (Top-Left)

1. Right-click **HUD_Canvas** → **UI → Text (TextMeshPro)**
2. Name: `ScoreText`
3. In **Inspector** → **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Top-Left |
| Pos X | 50 |
| Pos Y | -50 |
| Width | 300 |
| Height | 80 |

4. In **Text Mesh Pro** component:
   - **Text**: "Score: 000000"
   - **Font Size**: 36
   - **Alignment**: Top-Left

5. In **Color**: White

### 2.2 Timer Text (Top-Center)

1. Right-click **HUD_Canvas** → **UI → Text (TextMeshPro)**
2. Name: `TimerText`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Top-Center |
| Pos X | 0 |
| Pos Y | -50 |
| Width | 200 |
| Height | 80 |

4. **Text**: "Time: 00:00"
5. **Font Size**: 36
6. **Alignment**: Top-Center

### 2.3 Wave Text (Top-Right)

1. Right-click **HUD_Canvas** → **UI → Text (TextMeshPro)**
2. Name: `WaveText`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Top-Right |
| Pos X | -50 |
| Pos Y | -50 |
| Width | 200 |
| Height | 80 |

4. **Text**: "Wave: 1"
5. **Font Size**: 36
6. **Alignment**: Top-Right

### 2.4 HP/Health Bar (Bottom-Left) - Optional

1. Right-click **HUD_Canvas** → **UI → Image**
2. Name: `HealthBar_Background`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Bottom-Left |
| Pos X | 50 |
| Pos Y | 50 |
| Width | 200 |
| Height | 30 |

4. Color: Dark gray (50, 50, 50)

5. Create child:
   - Right-click HealthBar_Background → **UI → Image**
   - Name: `HealthBar_Fill`
   - **Rect Transform**: Set to full size
   - Color: Green (100, 200, 100)

---

## 🎮 STEP 3: GAME OVER SCREEN

### 3.1 Create Game Over Panel

1. Right-click **HUD_Canvas** → **UI → Panel**
2. Name: `GameOverPanel`
3. **Rect Transform**:
   - **Anchor Preset**: Stretch (All Corners)
   - Leave Pos and Size at 0

4. **Image** component:
   - **Source Image**: None (solid color)
   - **Color**: Black (0, 0, 0) with Alpha=150 (semi-transparent)

5. **Disable** at start:
   - Uncheck checkbox next to name in Hierarchy (or in Inspector)

### 3.2 Game Over Title

1. Right-click **GameOverPanel** → **UI → Text (TextMeshPro)**
2. Name: `GameOverTitle`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Top-Center |
| Pos Y | -100 |
| Width | 400 |
| Height | 100 |

4. **Text**: "GAME OVER"
5. **Font Size**: 60
6. **Color**: Red (255, 100, 100)
7. **Alignment**: Center

### 3.3 Final Score Display

1. Right-click **GameOverPanel** → **UI → Text (TextMeshPro)**
2. Name: `FinalScoreText`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Center |
| Pos Y | 50 |
| Width | 400 |
| Height | 100 |

4. **Text**: "FINAL SCORE\n000000"
5. **Font Size**: 48
6. **Color**: White
7. **Alignment**: Center

### 3.4 Stats Text

1. Duplicate **FinalScoreText**
2. Name: `StatsText`
3. **Pos Y**: -100
4. **Height**: 150

5. **Text**: "Enemies: 0\nCoins: 0\nTime: 0s"
6. **Font Size**: 32

### 3.5 Restart Button

1. Right-click **GameOverPanel** → **UI → Button (TextMeshPro)**
2. Name: `RestartButton`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Bottom-Center |
| Pos Y | 100 |
| Width | 200 |
| Height | 80 |

4. **Image** component (Button):
   - **Normal Color**: Green (100, 200, 100)
   - **Highlighted Color**: Lime (150, 255, 150)
   - **Pressed Color**: Dark green (50, 150, 50)

5. Click the **Text** child
6. **Text**: "RESTART"
7. **Font Size**: 32

---

## 📱 STEP 4: MOBILE TOUCH BUTTONS

### 4.1 Create Attack Button (Bottom-Right)

1. Right-click **HUD_Canvas** → **UI → Button (TextMeshPro)**
2. Name: `AttackButton`
3. **Rect Transform**:

| Property | Value |
|----------|-------|
| Anchor Preset | Bottom-Right |
| Pos X | -100 |
| Pos Y | 100 |
| Width | 100 |
| Height | 100 |

4. **Image** (Button):
   - **Normal Color**: Red (200, 50, 50)
   - **Highlighted Color**: Bright Red (255, 100, 100)
   - **Pressed Color**: Dark Red (150, 0, 0)

5. **Text** child:
   - **Text**: "ATTACK"
   - **Font Size**: 24

### 4.2 Create Joystick Area (Bottom-Left)

For mobile joystick (advanced - optional):

```csharp
public class MobileJoystick : MonoBehaviour
{
    public RectTransform joystickArea;
    public Image joystickBg;
    public Image joystickHandle;
    
    private Vector2 inputDirection;
    
    public void OnDrag(BaseEventData data)
    {
        PointerEventData pointerData = (PointerEventData)data;
        
        // Get position relative to joystick area
        RectTransformUtility.ScreenPointToLocalPointInRectangle(
            joystickArea, 
            pointerData.position, 
            null, 
            out Vector2 localPos
        );
        
        inputDirection = localPos / (joystickArea.sizeDelta / 2f);
        inputDirection = Vector2.ClampMagnitude(inputDirection, 1f);
    }
    
    public Vector2 GetInput()
    {
        return inputDirection;
    }
}
```

---

## 🎨 STEP 5: ANCHOR PRESETS GUIDE

### Visual Reference:

When you select an anchor preset:

```
Top-Left:          Top-Center:        Top-Right:
█░░░░░░░░░░░░░░░  ░░░░░█░░░░░░░░░░  ░░░░░░░░░░░░░░█
░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░
░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░

Center-Left:       Center:            Center-Right:
░░█░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░█░░
░░░░░░░░░░░░░░░░  ░░░░░█░░░░░░░░░░  ░░░░░░░░░░░░░░░
░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░

Bottom-Left:       Bottom-Center:     Bottom-Right:
░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░
░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░░  ░░░░░░░░░░░░░░░
█░░░░░░░░░░░░░░░  ░░░░░█░░░░░░░░░░  ░░░░░░░░░░░░░░█
```

---

## 🔧 STEP 6: ASPECT RATIO FITTER

For elements that should maintain aspect ratio:

1. Select UI element
2. **Add Component** → Search **"Aspect Ratio Fitter"**
3. **Aspect Mode**: Preferred
4. **Aspect Ratio**: 1 (for square buttons)

---

## 📱 STEP 7: TEST ON DIFFERENT RESOLUTIONS

### Test Responsiveness:

1. Press **Play**
2. In **Game** window, click **"Free Aspect"** dropdown
3. Test different resolutions:
   - 1920x1080 (Desktop)
   - 1280x720 (Tablet)
   - 540x960 (Mobile portrait)
   - 960x540 (Mobile landscape)

UI should adapt correctly!

---

## 📝 STEP 8: CONNECT UI TO MANAGERS

### 8.1 Assign UI Elements to UIManager

1. Select **_UIManager** in Hierarchy
2. In **Inspector** → **UIManager** script:

| Script Field | Assign From Hierarchy |
|-------------|----------------------|
| Score Text | ScoreText |
| Timer Text | TimerText |
| Wave Text | WaveText |
| Game Over Panel | GameOverPanel |
| Final Score Text | FinalScoreText |
| Stats Text | StatsText |
| Restart Button | RestartButton |

### 8.2 Setup Button Click Event

1. Select **RestartButton**
2. In **Inspector** → **Button** component
3. **On Click ()** section → Click **"+"**
4. Drag **_UIManager** into the object field
5. Dropdown function: **UIManager → RestartGame()**

---

## 💡 STEP 9: LAYOUT GROUP (OPTIONAL)

For organized UI:

1. Right-click **GameOverPanel** → **Layout → Vertical Layout Group**
2. Set spacing and padding
3. Child elements automatically arrange

---

## ✅ COMPLETION CHECKLIST

- ✅ Canvas created with scaler
- ✅ Score text (top-left, anchored)
- ✅ Timer text (top-center, anchored)
- ✅ Wave text (top-right, anchored)
- ✅ Game Over panel created
- ✅ Game Over title text
- ✅ Final score display
- ✅ Stats text (enemies, coins, time)
- ✅ Restart button with click event
- ✅ Attack button for mobile
- ✅ UI responds to different screen sizes
- ✅ All UI elements connected to UIManager

---

## 🎨 UI LAYOUT SUMMARY

```
┌─────────────────────────────────────────────┐
│ Score: 000000      Time: 00:00     Wave: 1  │
│                                             │
│                                             │
│                                             │
│                                             │
│                                             │
│                    [ATTACK BUTTON]           │
│                                             │
│            [Health Bar]                     │
└─────────────────────────────────────────────┘

Game Over Screen (Overlay):
┌─────────────────────────────────────────────┐
│            ═════ GAME OVER ═════            │
│                                             │
│          FINAL SCORE                        │
│              000000                         │
│                                             │
│  Enemies Defeated: 10                       │
│  Coins Collected: 5                         │
│  Duration: 45.3s                            │
│                                             │
│            [    RESTART    ]                │
└─────────────────────────────────────────────┘
```

---

## ⚠️ COMMON UI ISSUES

| Problem | Solution |
|---------|----------|
| UI moves on different resolutions | Use proper anchors |
| Text too small/large | Adjust font size or UI scaler |
| Button not clickable | Make sure it's Canvas child |
| UI disappears on mobile | Check canvas render mode |
| Text is blurry | Ensure font asset supports resolution |

---

## 🎮 TEST GAME FLOW

1. Press **Play**
2. Verify HUD displays correctly
3. See score increase when collecting coins
4. See timer counting up
5. See wave increase over time
6. Get defeated
7. Verify Game Over screen appears
8. Click Restart button
9. Game restarts cleanly

---

## 📝 NEXT STEPS

1. Go to `12_Build_and_APK.md` - Build for Android
2. Then `13_Final_Project_Structure.md` - Package project

---

**Your responsive UI is now complete and mobile-friendly!** 📱
