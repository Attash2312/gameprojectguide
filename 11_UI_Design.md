# 11 - UI Design (Responsive)

This section creates a responsive HUD and Game Over screen with anchor-based layout.

## Step 1: Canvas

1. Create Canvas named HUD_Canvas
2. Add Canvas Scaler
   - UI Scale Mode: Scale with Screen Size
   - Reference Resolution: 1920x1080

## Step 2: HUD Text

Create TextMeshPro elements:
- ScoreText (top-left)
- TimerText (top-center)
- WaveText (top-right)
- EnemyCountText (top-right, below wave)

Use anchors for each position.

## Step 3: Game Over Panel

1. Create Panel named GameOverPanel
2. Stretch to full screen with semi-transparent black
3. Add texts:
   - GameOverTitle
   - FinalScoreText
   - StatsText
4. Add RestartButton

Disable GameOverPanel at start.

## Step 4: Mobile Controls

Option A: SimpleTouchInput (recommended)
- Add MobileInput object
- Attach SimpleTouchInput
- Assign PlayerController

Option B: Attack Button
- Add a button bottom-right
- OnClick: PlayerController.RequestAttack()

## Step 5: Wire UIManager

Assign UI references in UIManager:
- ScoreText
- TimerText
- WaveText
- EnemyCountText
- GameOverPanel
- FinalScoreText
- StatsText
- RestartButton

Next: 12_Build_and_APK.md