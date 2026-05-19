# 08 - Animations (Mixamo)

This section sets up animation controllers for the player and enemies.

## Step 1: Import Animations

1. Download animations from Mixamo without skin
2. Import all animation FBX files to Assets/Characters/Animations
3. For each animation FBX:
   - Rig type: Humanoid
   - Apply

## Step 2: Player Animator Controller

1. Create PlayerAnimator controller in Assets/Characters/Animations
2. Drag in states: Idle, Run, Attack, Hit, Death
3. Create parameters:
   - isRunning (bool)
   - moveX (float)
   - moveZ (float)
   - attack (trigger)
   - hit (trigger)
   - death (trigger)

Transitions:
- Idle <-> Run using isRunning
- Any State -> Attack (attack trigger)
- Any State -> Hit (hit trigger)
- Any State -> Death (death trigger)
- Attack -> Idle with exit time

Assign the controller to the Player Animator component.

## Step 3: Enemy Animator Controller

1. Create EnemyAnimator controller
2. Drag in states: Idle, Run, Attack, Hit, Death
3. Create parameters:
   - speed (float)
   - attack (trigger)
   - hit (trigger)
   - death (trigger)

Transitions:
- Idle <-> Run using speed
- Any State -> Attack, Hit, Death

Assign to the enemy prefab Animator.

Next: 09_Effects_and_Visuals.md