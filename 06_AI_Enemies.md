# 06 - AI ENEMIES: NavMesh & Enemy Behavior

## 📋 OVERVIEW

In this section, you'll create:
- ✅ NavMesh for arena pathfinding
- ✅ Enemy script with patrol/chase behavior
- ✅ Enemy detection using raycasting
- ✅ Attacking system
- ✅ Death & respawn

---

## 🗺️ STEP 1: BAKE NAVMESH

### 1.1 Open NavMesh Baking Window
1. Click **"Window"** menu (top)
2. Go to **"AI"** → **"Navigation"**
3. **Navigation** panel opens (usually as new tab)

### 1.2 Mark Ground as Walkable
1. In **Hierarchy**, select **Arena_Ground**
2. In **Inspector**, check **"Navigation Static"** checkbox
3. A dropdown appears → select **"Walkable"**

### 1.3 Mark Walls as Obstacles
1. Select **Wall_North** in Hierarchy
2. In **Inspector**, check **"Navigation Static"**
3. Select **"Not Walkable"** from dropdown
4. Repeat for **Wall_South**, **Wall_East**, **Wall_West**

### 1.4 Mark Spawn Points as Walkable
1. Select **SpawnPoints** (parent)
2. Uncheck **"Navigation Static"** (spawn points aren't obstacles)

### 1.5 Bake NavMesh
1. In **Navigation** panel, click **"Bake"** tab
2. Keep default settings:
   - **Agent Radius**: 0.5
   - **Agent Height**: 2
   - **Max Slope**: 45
3. Click **"Bake"** button (blue)
4. Wait 10-20 seconds for processing

### 1.6 Verify NavMesh
1. In **Navigation** panel, click **"Agents"** tab
2. You should see the walkable area highlighted in blue on the ground
3. It should cover the entire arena minus the walls

---

## 🧟 STEP 2: CREATE ENEMY SCRIPT

### 2.1 Create Enemy Script
1. In **Project** → `Assets/Scripts/Enemy/`
2. Create new C# script: `Enemy.cs`
3. **DELETE** default code and paste this:

```csharp
using UnityEngine;
using UnityEngine.AI;
using System.Collections;

public class Enemy : MonoBehaviour
{
    [Header("References")]
    private NavMeshAgent navAgent;
    private Animator animator;
    private Transform player;
    
    [Header("Detection")]
    public float detectionRange = 15f;
    private bool canSeePlayer = false;
    
    [Header("Combat")]
    public float attackRange = 2f;
    public float attackCooldown = 1.5f;
    private float lastAttackTime = 0f;
    
    [Header("Health")]
    public float maxHealth = 50f;
    private float currentHealth;
    
    [Header("States")]
    private bool isDead = false;
    private bool isAttacking = false;
    
    [Header("Patrol")]
    public float patrolWaitTime = 3f;
    private float patrolWaitCounter = 0f;
    
    [Header("Effects")]
    public ParticleSystem deathParticle;

    void Start()
    {
        navAgent = GetComponent<NavMeshAgent>();
        animator = GetComponent<Animator>();
        player = GameObject.FindGameObjectWithTag("Player").transform;
        
        currentHealth = maxHealth;
        
        if (navAgent == null)
            Debug.LogError("NavMeshAgent not found on enemy!");
        if (animator == null)
            Debug.LogError("Animator not found on enemy!");
    }

    void Update()
    {
        if (isDead)
            return;

        // Detect player
        DetectPlayer();

        // Behavior based on state
        if (canSeePlayer && player != null)
        {
            ChasePlayer();
        }
        else
        {
            Patrol();
        }

        // Update animation
        UpdateAnimation();
    }

    void DetectPlayer()
    {
        if (player == null)
            return;

        float distanceToPlayer = Vector3.Distance(transform.position, player.position);
        canSeePlayer = false;

        if (distanceToPlayer <= detectionRange)
        {
            // Raycast to check line of sight
            Vector3 directionToPlayer = (player.position - transform.position).normalized;
            Ray ray = new Ray(transform.position + Vector3.up, directionToPlayer);
            
            if (Physics.Raycast(ray, distanceToPlayer, LayerMask.GetMask("Default")))
            {
                RaycastHit hit;
                if (Physics.Raycast(ray, out hit, distanceToPlayer))
                {
                    if (hit.collider.CompareTag("Player"))
                    {
                        canSeePlayer = true;
                    }
                }
            }
        }
    }

    void ChasePlayer()
    {
        if (player == null)
            return;

        float distanceToPlayer = Vector3.Distance(transform.position, player.position);

        if (distanceToPlayer > attackRange)
        {
            // Move toward player
            navAgent.SetDestination(player.position);
        }
        else
        {
            // In attack range - stop moving
            navAgent.velocity = Vector3.zero;
            
            // Face player
            Vector3 lookDirection = (player.position - transform.position).normalized;
            transform.rotation = Quaternion.LookRotation(lookDirection);
            
            // Attack if cooled down
            if (Time.time >= lastAttackTime + attackCooldown)
            {
                AttackPlayer();
                lastAttackTime = Time.time;
            }
        }
    }

    void Patrol()
    {
        if (navAgent.hasPath && !navAgent.pathPending)
        {
            // Moving to patrol point
            if (navAgent.remainingDistance < 0.5f)
            {
                // Reached patrol point - wait
                patrolWaitCounter -= Time.deltaTime;
                
                if (patrolWaitCounter <= 0)
                {
                    // Pick new random patrol point
                    Vector3 randomPosition = GetRandomPatrolPoint();
                    navAgent.SetDestination(randomPosition);
                    patrolWaitCounter = patrolWaitTime;
                }
            }
        }
    }

    Vector3 GetRandomPatrolPoint()
    {
        float randomX = Random.Range(-20f, 20f);
        float randomZ = Random.Range(-20f, 20f);
        return new Vector3(randomX, 0, randomZ);
    }

    void AttackPlayer()
    {
        if (animator != null)
        {
            animator.SetTrigger("attack");
            isAttacking = true;
        }

        // Raycast to hit player
        Vector3 directionToPlayer = (player.position - transform.position).normalized;
        Ray ray = new Ray(transform.position + Vector3.up, directionToPlayer);
        
        if (Physics.Raycast(ray, out RaycastHit hit, attackRange))
        {
            if (hit.collider.CompareTag("Player"))
            {
                PlayerHealth playerHealth = player.GetComponent<PlayerHealth>();
                if (playerHealth != null)
                {
                    playerHealth.TakeDamage(10);
                    Debug.Log("Enemy attacked player!");
                }
            }
        }
    }

    void UpdateAnimation()
    {
        if (animator == null)
            return;

        // Set movement speed for animation blending
        float speed = navAgent.velocity.magnitude;
        animator.SetFloat("speed", speed);
        
        // Face direction of movement
        if (speed > 0.1f)
        {
            Vector3 moveDirection = navAgent.velocity.normalized;
            transform.rotation = Quaternion.LookRotation(moveDirection);
        }
    }

    public void TakeDamage(float damage)
    {
        if (isDead)
            return;

        currentHealth -= damage;
        
        // Play hit animation
        if (animator != null)
            animator.SetTrigger("hit");

        // Spawn particle effect
        if (deathParticle != null)
        {
            Instantiate(deathParticle, transform.position, Quaternion.identity);
        }

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        isDead = true;
        
        // Play death animation
        if (animator != null)
            animator.SetTrigger("death");

        // Stop moving
        navAgent.velocity = Vector3.zero;

        // Spawn death particle
        if (deathParticle != null)
        {
            Instantiate(deathParticle, transform.position, Quaternion.identity);
        }

        // Destroy after animation (2 seconds)
        Destroy(gameObject, 2f);
    }

    // Public getter for health
    public float GetHealth()
    {
        return currentHealth;
    }

    public float GetMaxHealth()
    {
        return maxHealth;
    }

    public bool IsDead()
    {
        return isDead;
    }
}
```

### 2.2 Attach Script to Enemy Character
1. In **Hierarchy**, select **Mutant** (or your enemy character)
2. **Add Component** → Search "Enemy" and select `Enemy.cs`

---

## 🧭 STEP 3: ADD NAVMESH AGENT

### 3.1 Add NavMesh Agent Component
1. Select **Mutant** (enemy) in Hierarchy
2. **Add Component** → Search **"Nav Mesh Agent"**
3. In **Inspector** settings:
   - **Agent Type**: Humanoid (or Default)
   - **Base Offset**: 1 (so it walks on ground)
   - **Stoppingdistance**: 0.5
   - **Auto Braking**: Checked

### 3.2 Verify NavMesh Agent Settings
- Speed: 3.5
- Stopping Distance: 0.5
- Auto Braking: ✓

---

## 🧠 STEP 4: ANIMATOR FOR ENEMY

### 4.1 Create Enemy Animator Controller
1. In **Project** → `Assets/Characters/Animations/`
2. Create new Animator Controller: `EnemyAnimator`
3. Double-click to open

### 4.2 Add Animation States
1. From Project, drag **Idle** animation into the Animator
2. Drag **Running** animation (create new state)
3. Drag **Attack** animation (create new state)
4. Drag **Hit** animation (create new state)
5. Drag **Death** animation (create new state)

### 4.3 Create Transitions
**Idle → Running**:
1. Right-click Idle → Make Transition → click Running
2. Select transition arrow
3. In **Inspector** → Add Condition: **speed > 0.1** (float)

**Running → Idle**:
1. Right-click Running → Make Transition → click Idle
2. Add Condition: **speed < 0.1** (float)

**Any → Attack**:
1. Right-click Idle → Make Transition → click Attack
2. Add Condition: **attack** (trigger)
3. Repeat from Running state

**Any → Hit**:
1. Create transitions with condition: **hit** (trigger)

**Any → Death**:
1. Create transitions with condition: **death** (trigger)

### 4.4 Assign Animator to Enemy
1. Select **Mutant** in Hierarchy
2. Find **Animator** component (already exists)
3. Drag `EnemyAnimator` into **Controller** field

---

## 🧬 STEP 5: PLAYER HEALTH SCRIPT

The Enemy script calls `PlayerHealth.TakeDamage()`, so we need to create that:

### 5.1 Create PlayerHealth Script
1. In **Project** → `Assets/Scripts/Player/`
2. Create: `PlayerHealth.cs`

```csharp
using UnityEngine;
using UnityEngine.UI;
using System.Collections;

public class PlayerHealth : MonoBehaviour
{
    [Header("Health")]
    public float maxHealth = 100f;
    private float currentHealth;

    [Header("Effects")]
    public ParticleSystem hitParticle;

    [Header("Feedback")]
    public Image damageFlash;
    public float flashDuration = 0.2f;

    private Animator animator;
    private bool isDead = false;

    void Start()
    {
        currentHealth = maxHealth;
        animator = GetComponent<Animator>();
    }

    public void TakeDamage(float damage)
    {
        if (isDead)
            return;

        currentHealth -= damage;
        
        // Play hit animation
        if (animator != null)
        {
            animator.SetTrigger("hit");
        }

        // Spawn particle effect
        if (hitParticle != null)
        {
            Instantiate(hitParticle, transform.position + Vector3.up, Quaternion.identity);
        }

        if (damageFlash != null)
        {
            StartCoroutine(DamageFlash());
        }

        Debug.Log("Player Health: " + currentHealth);

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        isDead = true;
        if (animator != null)
        {
            animator.SetTrigger("death");
        }
        
        // Trigger Game Over (we'll handle this in UI manager)
        GameManager.Instance.GameOver();
        
        // Disable movement
        GetComponent<PlayerController>().enabled = false;
    }

    public float GetHealth()
    {
        return currentHealth;
    }

    public float GetMaxHealth()
    {
        return maxHealth;
    }

    public bool IsDead()
    {
        return isDead;
    }

    IEnumerator DamageFlash()
    {
        damageFlash.color = new Color(1f, 0f, 0f, 0.5f);
        yield return new WaitForSeconds(flashDuration);
        damageFlash.color = new Color(1f, 0f, 0f, 0f);
    }
}
```

### 5.2 Attach PlayerHealth to Player
1. Select **Player** in Hierarchy
2. **Add Component** → Attach `PlayerHealth.cs`

---

## 🧟 STEP 6: CREATE ENEMY PREFAB

### 6.1 Make Enemy Reusable
1. Select **Mutant** (enemy) in Hierarchy
2. Ensure it has:
   - ✅ Enemy.cs script
   - ✅ NavMesh Agent
   - ✅ Animator with EnemyAnimator
   - ✅ Rigidbody
   - ✅ Collider
   
### 6.2 Drag to Prefabs
1. Drag **Mutant** into `Assets/Prefabs/Enemies/`
2. Name the prefab: `Enemy_Mutant`
3. Delete the instance from Hierarchy

### 6.3 Test Enemy Spawning
1. In Hierarchy, right-click → **3D Object → 3D Model → From File**
2. Select `Enemy_Mutant` prefab
3. Place it in the scene
4. Press **Play** to test

---

## ⚙️ STEP 7: CONFIGURE ENEMY SETTINGS

### 7.1 Adjust Enemy Parameters (Inspector)
Select an enemy instance and adjust:
- **Detection Range**: 15 (how far they see player)
- **Attack Range**: 2 (distance to attack)
- **Attack Cooldown**: 1.5 (seconds between attacks)
- **Max Health**: 50 (health per enemy)

### 7.2 Patrol Behavior
- **Patrol Wait Time**: 3 (seconds to wait at patrol point)

---

## 🎮 STEP 8: TEST ENEMY AI

### 8.1 Spawn Test Enemy
1. In Hierarchy, instantiate one Enemy_Mutant
2. Position it somewhere visible (e.g., X=10, Z=10)

### 8.2 Test Behavior
Press **Play**:
1. Enemy should patrol around randomly
2. When you get close, it should chase you
3. When within attack range, it should attack
4. Try pressing **Spacebar** to attack it back
5. Enemy should die after enough hits

### 8.3 Debug
If enemy doesn't move:
- Check NavMesh Agent is attached
- Verify NavMesh was baked
- Check Animator controller is assigned

If enemy doesn't detect player:
- Check "Walkable" areas on NavMesh
- Adjust detection range higher

---

## ✅ COMPLETION CHECKLIST

- ✅ NavMesh baked on arena
- ✅ Enemy.cs script created and configured
- ✅ PlayerHealth.cs script created
- ✅ Enemy has NavMeshAgent component
- ✅ Enemy Animator created with all states
- ✅ Enemy patrol behavior working
- ✅ Enemy chase behavior working
- ✅ Enemy attack behavior working
- ✅ Raycast detection working
- ✅ Enemy prefab created

---

## 📊 ENEMY PARAMETERS REFERENCE

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Detection Range | 15 | See player from this distance |
| Attack Range | 2 | Distance to start attacking |
| Attack Cooldown | 1.5s | Time between attacks |
| Max Health | 50 | Health points |
| Patrol Wait | 3s | Time at patrol point |
| NavAgent Speed | 3.5 | Movement speed |

---

## 🐛 TROUBLESHOOTING

| Problem | Solution |
|---------|----------|
| Enemy stuck in place | Check NavMesh baked correctly |
| Enemy won't see player | Increase Detection Range or check NavMesh |
| Enemy not attacking | Check PlayerHealth script attached to player |
| Animation plays for wrong action | Verify Animator transitions |

---

## 📝 NEXT STEPS

1. Go to `07_Gameplay_Systems.md` - Add spawning and scoring
2. Then `08_Animations.md` - Fine-tune animation timing

---

**Enemies are now fully functional! Time to spawn them automatically.** 🧟‍♂️
