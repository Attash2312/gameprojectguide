# 10 - COROUTINES: IEnumerator Patterns Explained

## 📋 OVERVIEW

**Coroutines** are one of the 13 required concepts. They allow you to spread actions over multiple frames.

This guide explains:
- ✅ What are IEnumerators
- ✅ Why use coroutines
- ✅ Common patterns in this project
- ✅ How to create and start coroutines
- ✅ Advanced coroutine techniques

---

## 🎯 WHAT IS A COROUTINE?

A **coroutine** is a function that can pause execution and resume later.

**Normal Function** (executes all at once):
```csharp
void Spawn()
{
    SpawnEnemy();    // Immediate
    SpawnEnemy();    // Immediate
    SpawnEnemy();    // Immediate
}
// All 3 spawn instantly
```

**Coroutine** (spreads over time):
```csharp
IEnumerator SpawnRoutine()
{
    SpawnEnemy();    // Spawn 1
    yield return new WaitForSeconds(2f);  // Wait 2 seconds
    
    SpawnEnemy();    // Spawn 2
    yield return new WaitForSeconds(2f);  // Wait 2 seconds
    
    SpawnEnemy();    // Spawn 3
}
// Enemies spawn 2 seconds apart
```

---

## 🔑 KEY CONCEPTS

### `yield return`
Pauses the coroutine and resumes on the next occurrence.

### Common `yield return` types:

| Code | Effect |
|------|--------|
| `yield return null;` | Resume next frame |
| `yield return new WaitForSeconds(2f);` | Wait 2 seconds (game time) |
| `yield return new WaitForSecondsRealtime(2f);` | Wait 2 seconds (real time, ignores time scale) |
| `yield return new WaitUntil(() => condition);` | Wait until condition is true |
| `yield return new WaitWhile(() => condition);` | Wait while condition is true |
| `yield return StartCoroutine(OtherRoutine());` | Wait for another coroutine to finish |

---

## 💡 PATTERN 1: SPAWNING WITH DELAYS

**Used in**: `SpawnManager.cs`

```csharp
IEnumerator SpawnEnemyRoutine()
{
    while (isSpawning)
    {
        // Wait before spawning
        yield return new WaitForSeconds(5f);
        
        // Spawn enemy
        if (currentEnemyCount < maxEnemiesPerWave)
        {
            SpawnEnemy();
        }
    }
}
```

**What happens**:
1. Coroutine starts
2. Waits 5 seconds
3. Spawns enemy
4. Loop returns to start
5. Waits 5 seconds again
6. Repeats until `isSpawning` is false

**Called like**:
```csharp
StartCoroutine(SpawnEnemyRoutine());
```

---

## 💡 PATTERN 2: DELAYED ACTION

**Used in**: Various places

```csharp
// Execute action after delay
StartCoroutine(DelayedAction(2f, () => {
    Debug.Log("This runs after 2 seconds");
}));

IEnumerator DelayedAction(float delay, System.Action action)
{
    yield return new WaitForSeconds(delay);
    action?.Invoke();
}
```

**Practical example** - Show game over screen after 2 seconds:

```csharp
IEnumerator ShowGameOverDelayed()
{
    yield return new WaitForSeconds(2f);
    gameOverPanel.SetActive(true);
}

// Start coroutine:
StartCoroutine(ShowGameOverDelayed());
```

---

## 💡 PATTERN 3: PARTICLE EFFECT WITH LIFETIME

**Used in**: `PlayerHealth.cs`

```csharp
IEnumerator ShowHitEffect()
{
    // Spawn particle
    ParticleSystem particle = Instantiate(hitParticle, transform.position, Quaternion.identity);
    
    // Wait for particle to finish
    yield return new WaitForSeconds(particle.main.duration);
    
    // Particle automatically destroyed after duration
}
```

---

## 💡 PATTERN 4: LOOPING ACTION WITH CONDITION

**Used in**: `SpawnManager.cs` Wave Progression

```csharp
IEnumerator WaveProgressionRoutine()
{
    while (isSpawning)  // Loop while game is running
    {
        yield return new WaitForSeconds(30f);  // Wait 30 seconds
        
        // Then progress to next wave
        ProgressToNextWave();
    }
}
```

**Real-world use**:
- Every 30 seconds, increase difficulty
- Spawning becomes faster
- More enemies spawn simultaneously

---

## 💡 PATTERN 5: TRACKING WITH COROUTINE

**Used in**: `SpawnManager.cs` Enemy Death Tracking

```csharp
IEnumerator TrackEnemyDeath(Enemy enemy)
{
    // Keep checking until enemy is dead
    while (!enemy.IsDead())
    {
        yield return null;  // Check every frame
    }
    
    // Once dead, do something
    currentEnemyCount--;
    GameManager.Instance.OnEnemyDefeated(100);
}
```

**Why use this**:
- Don't need to check every frame in Update()
- Cleaner than manual bookkeeping
- Automatically stops when enemy dies

---

## 💡 PATTERN 6: SEQUENTIAL ANIMATIONS

```csharp
IEnumerator AttackSequence()
{
    // Play attack animation
    animator.SetTrigger("attack");
    yield return new WaitForSeconds(0.5f);  // Wait for attack wind-up
    
    // Deal damage
    DealDamage();
    yield return new WaitForSeconds(0.3f);  // Attack duration
    
    // Return to idle
    animator.SetTrigger("idle");
}

// Call it:
StartCoroutine(AttackSequence());
```

---

## 💡 PATTERN 7: COOLDOWN SYSTEM

```csharp
float lastAttackTime = 0f;
public float attackCooldown = 1.5f;

public void Attack()
{
    if (Time.time >= lastAttackTime + attackCooldown)
    {
        PerformAttack();
        lastAttackTime = Time.time;
    }
}

// OR using coroutine:
bool canAttack = true;

IEnumerator AttackCooldown()
{
    canAttack = false;
    yield return new WaitForSeconds(attackCooldown);
    canAttack = true;
}

public void Attack()
{
    if (canAttack)
    {
        PerformAttack();
        StartCoroutine(AttackCooldown());
    }
}
```

---

## ✅ HOW TO USE COROUTINES IN YOUR PROJECT

### Starting a Coroutine:

```csharp
// From any MonoBehaviour:
StartCoroutine(MyRoutine());

// With parameters:
StartCoroutine(WaitAndSpawn(5f));
```

### Stopping a Coroutine:

```csharp
// Stop specific coroutine:
StopCoroutine(MyRoutine());

// Stop all coroutines on object:
StopAllCoroutines();

// Or use a string (slower):
StopCoroutine("MyRoutine");
```

### Coroutine Name Convention:

```csharp
// Name ends with "Routine" or "Coroutine"
IEnumerator SpawnRoutine()  ✓ Good
IEnumerator EnemySpawning()  ✓ Good
IEnumerator Spawn()  ✓ Acceptable
IEnumerator MyCoroutine123()  ✗ Confusing
```

---

## 📝 COROUTINES IN SURVIVOR ARENA PROJECT

Here's where coroutines are used:

### 1. **SpawnManager.cs**

```csharp
// Spawn enemies every 5 seconds
IEnumerator SpawnEnemyRoutine()
IEnumerator SpawnCoinRoutine()
IEnumerator WaveProgressionRoutine()
IEnumerator TrackEnemyDeath(Enemy enemy)
```

**Purpose**: Spread spawning over time rather than instant

### 2. **PlayerHealth.cs**

```csharp
IEnumerator DamageFlash()
```

**Purpose**: Red flash effect for damage feedback

### 3. **GameManager.cs**

(No coroutines directly, but other managers use them)

---

## ⚠️ COMMON MISTAKES

### Mistake 1: Forgetting `yield return`
```csharp
// WRONG - no yield return, just a normal function:
IEnumerator DoSomething()
{
    Debug.Log("This happens immediately");
    Debug.Log("This also happens immediately");
}

// CORRECT:
IEnumerator DoSomething()
{
    Debug.Log("Immediately");
    yield return new WaitForSeconds(2f);
    Debug.Log("After 2 seconds");
}
```

### Mistake 2: Not storing StopCoroutine reference
```csharp
// WRONG - can't stop later:
StartCoroutine(MyRoutine());

// CORRECT - can stop if needed:
Coroutine myRoutine = StartCoroutine(MyRoutine());
StopCoroutine(myRoutine);
```

### Mistake 3: Using coroutine when `yield` isn't needed
```csharp
// BAD - wastes CPU:
IEnumerator JustSpawn()
{
    SpawnEnemy();
    yield return null;  // Unnecessary!
}

// GOOD - normal method:
void JustSpawn()
{
    SpawnEnemy();
}
```

### Mistake 4: Infinite loops without exit
```csharp
// WRONG - will crash:
IEnumerator BadRoutine()
{
    while (true)
    {
        // Do something
        yield return null;
    }
    // Only stops when object is destroyed!
}

// GOOD - exit condition:
IEnumerator GoodRoutine()
{
    while (isActive)
    {
        // Do something
        yield return new WaitForSeconds(1f);
    }
}
```

---

## 🎮 PRACTICAL EXERCISE

Add a cooldown system using coroutines:

```csharp
public class PickupCooldown : MonoBehaviour
{
    private bool canPickup = true;

    public void OnPickup()
    {
        if (!canPickup)
            return;

        Debug.Log("Picked up item!");
        StartCoroutine(PickupCooldown(1f));
    }

    IEnumerator PickupCooldown(float cooldownTime)
    {
        canPickup = false;
        
        // Wait for cooldown
        yield return new WaitForSeconds(cooldownTime);
        
        // Ready for next pickup
        canPickup = true;
        Debug.Log("Pickup ready!");
    }
}
```

---

## 📊 COROUTINE REFERENCE

| Pattern | Use Case | Example |
|---------|----------|---------|
| **Wait Delay** | Delay before action | `yield return new WaitForSeconds(2f);` |
| **While Loop** | Repeat until condition | `while (active) { yield return null; }` |
| **Tracking** | Monitor object state | `while (!enemy.dead) { yield return null; }` |
| **Chaining** | Sequential steps | Multiple `yield return` in sequence |
| **Animation** | Coordinate with animation time | `yield return new WaitForSeconds(animator.GetCurrentAnimatorClipInfo(0)[0].clip.length);` |

---

## ✅ COROUTINE CHECKLIST

- ✅ Understanding `IEnumerator` and `yield return`
- ✅ Using `WaitForSeconds` for delays
- ✅ Starting coroutines with `StartCoroutine()`
- ✅ Stopping coroutines with `StopCoroutine()`
- ✅ Using coroutines for spawning (in project)
- ✅ Using coroutines for effects (in project)
- ✅ Understanding infinite loops with `while(true)`
- ✅ Knowing when NOT to use coroutines

---

## 🎓 WHY COROUTINES MATTER

Coroutines are essential for:
1. **Timing**: Spread actions over frames
2. **Readability**: Code reads top-to-bottom
3. **Game Feel**: Smooth, timed interactions
4. **Performance**: Don't waste cycles checking conditions
5. **State Management**: Pause/resume functionality

---

## 📝 NEXT STEPS

1. Go to `11_UI_Design.md` - Build responsive UI
2. Then `12_Build_and_APK.md` - Build for Android
3. Finally `13_Final_Project_Structure.md` - Project packaging

---

**You now understand coroutines - a powerful Unity concept!** ⏱️
