# 06 - AI Enemies (NavMesh)

This section adds enemy AI using NavMeshAgent and a full PlayerHealth script.

## Step 1: Bake NavMesh

1. Window > AI > Navigation
2. Select Arena_Ground
3. Enable Navigation Static and set Walkable
4. Select all walls and set Not Walkable
5. Bake the NavMesh

## Step 2: Enemy.cs

Create Assets/Scripts/Enemy/Enemy.cs and paste:

```csharp
using UnityEngine;
using UnityEngine.AI;

public class Enemy : MonoBehaviour
{
    private NavMeshAgent navAgent;
    private Animator animator;
    private Transform player;

    public float detectionRange = 15f;
    public float attackRange = 2f;
    public float attackCooldown = 1.5f;
    public float maxHealth = 50f;

    private float currentHealth;
    private float lastAttackTime = 0f;
    private bool isDead = false;

    void Start()
    {
        navAgent = GetComponent<NavMeshAgent>();
        animator = GetComponent<Animator>();
        player = GameObject.FindGameObjectWithTag("Player")?.transform;
        currentHealth = maxHealth;
    }

    void Update()
    {
        if (isDead || player == null)
            return;

        float distanceToPlayer = Vector3.Distance(transform.position, player.position);

        if (distanceToPlayer <= detectionRange)
        {
            ChasePlayer(distanceToPlayer);
        }
        else
        {
            Idle();
        }

        if (animator != null)
        {
            animator.SetFloat("speed", navAgent.velocity.magnitude);
        }
    }

    void ChasePlayer(float distanceToPlayer)
    {
        if (distanceToPlayer > attackRange)
        {
            navAgent.SetDestination(player.position);
        }
        else
        {
            navAgent.velocity = Vector3.zero;
            Vector3 lookDirection = (player.position - transform.position).normalized;
            transform.rotation = Quaternion.LookRotation(lookDirection);

            if (Time.time >= lastAttackTime + attackCooldown)
            {
                AttackPlayer();
                lastAttackTime = Time.time;
            }
        }
    }

    void Idle()
    {
        navAgent.velocity = Vector3.zero;
    }

    void AttackPlayer()
    {
        if (animator != null)
            animator.SetTrigger("attack");

        Ray ray = new Ray(transform.position + Vector3.up, transform.forward);
        if (Physics.Raycast(ray, out RaycastHit hit, attackRange))
        {
            if (hit.collider.CompareTag("Player"))
            {
                PlayerHealth ph = hit.collider.GetComponent<PlayerHealth>();
                if (ph != null)
                    ph.TakeDamage(10);
            }
        }
    }

    public void TakeDamage(float damage)
    {
        if (isDead)
            return;

        currentHealth -= damage;

        if (animator != null)
            animator.SetTrigger("hit");

        if (currentHealth <= 0)
            Die();
    }

    void Die()
    {
        isDead = true;
        if (animator != null)
            animator.SetTrigger("death");

        navAgent.velocity = Vector3.zero;
        Destroy(gameObject, 2f);
    }

    public bool IsDead()
    {
        return isDead;
    }
}
```

## Step 3: PlayerHealth.cs

Create Assets/Scripts/Player/PlayerHealth.cs and paste:

```csharp
using UnityEngine;
using UnityEngine.UI;
using System.Collections;

public class PlayerHealth : MonoBehaviour
{
    public float maxHealth = 100f;
    public ParticleSystem hitParticle;
    public Image damageFlash;
    public float flashDuration = 0.2f;

    private float currentHealth;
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

        if (animator != null)
            animator.SetTrigger("hit");

        if (hitParticle != null)
            Instantiate(hitParticle, transform.position + Vector3.up, Quaternion.identity);

        if (damageFlash != null)
            StartCoroutine(DamageFlash());

        if (currentHealth <= 0)
            Die();
    }

    void Die()
    {
        isDead = true;
        if (animator != null)
            animator.SetTrigger("death");

        GameManager.Instance.GameOver();
        GetComponent<PlayerController>().enabled = false;
    }

    IEnumerator DamageFlash()
    {
        damageFlash.color = new Color(1f, 0f, 0f, 0.5f);
        yield return new WaitForSeconds(flashDuration);
        damageFlash.color = new Color(1f, 0f, 0f, 0f);
    }
}
```

## Step 4: Enemy Prefab Setup

1. Drag a zombie model into the scene and name it Enemy
2. Add NavMeshAgent, Enemy script, Capsule Collider
3. Assign Animator Controller (see 08_Animations.md)
4. Drag to Assets/Prefabs/Enemies as Enemy_Zombie prefab

Next: 07_Gameplay_Systems.md