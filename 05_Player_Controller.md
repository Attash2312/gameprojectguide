# 05 - Player Controller and Camera

This section adds full player movement, attack, and camera follow scripts. All code is complete and copy-ready.

## Step 1: PlayerController.cs

Create a script in Assets/Scripts/Player named PlayerController.cs and paste:

```csharp
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    [Header("Movement")]
    public float moveSpeed = 10f;

    [Header("Physics")]
    private Rigidbody rb;
    private Vector3 movement = Vector3.zero;

    [Header("Input")]
    public bool allowKeyboardInput = true;
    private Vector2 mobileMoveInput = Vector2.zero;
    private bool attackRequested = false;

    [Header("Animation")]
    private Animator animator;
    private Vector3 lastFacingDirection = Vector3.forward;

    [Header("Attack")]
    public float attackRange = 2f;
    public float attackCooldown = 0.5f;
    private float lastAttackTime = 0f;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
        animator = GetComponent<Animator>();

        if (animator == null)
        {
            Debug.LogWarning("Animator not found on player!");
        }
    }

    void Update()
    {
        HandleInput();
        HandleRotation();
        HandleAttack();
    }

    void FixedUpdate()
    {
        ApplyMovement();
    }

    void HandleInput()
    {
        movement = Vector3.zero;

        if (allowKeyboardInput)
        {
            if (Input.GetKey(KeyCode.W))
                movement.z += 1;
            if (Input.GetKey(KeyCode.S))
                movement.z -= 1;
            if (Input.GetKey(KeyCode.A))
                movement.x -= 1;
            if (Input.GetKey(KeyCode.D))
                movement.x += 1;
        }

        if (mobileMoveInput.sqrMagnitude > 0.01f)
        {
            movement = new Vector3(mobileMoveInput.x, 0f, mobileMoveInput.y);
        }

        if (movement.magnitude > 1f)
            movement = movement.normalized;

        if (animator != null)
        {
            animator.SetBool("isRunning", movement.sqrMagnitude > 0.01f);
            animator.SetFloat("moveX", movement.x);
            animator.SetFloat("moveZ", movement.z);
        }
    }

    void HandleRotation()
    {
        if (movement.sqrMagnitude > 0.01f)
        {
            lastFacingDirection = movement;
            Quaternion targetRotation = Quaternion.LookRotation(movement);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime * 10f);
        }
    }

    void ApplyMovement()
    {
        if (movement.sqrMagnitude > 0.01f)
        {
            Vector3 newVelocity = movement * moveSpeed;
            newVelocity.y = rb.velocity.y;
            rb.velocity = newVelocity;
        }
        else
        {
            rb.velocity = new Vector3(0f, rb.velocity.y, 0f);
        }
    }

    void HandleAttack()
    {
        bool keyboardAttack = allowKeyboardInput && Input.GetKeyDown(KeyCode.Space);
        bool mouseAttack = allowKeyboardInput && Input.GetMouseButtonDown(0);

        if (keyboardAttack || mouseAttack || attackRequested)
        {
            attackRequested = false;

            if (Time.time >= lastAttackTime + attackCooldown)
            {
                PerformAttack();
                lastAttackTime = Time.time;
            }
        }
    }

    void PerformAttack()
    {
        if (animator != null)
        {
            animator.SetTrigger("attack");
        }

        Ray ray = new Ray(transform.position + Vector3.up * 0.5f, lastFacingDirection);
        RaycastHit[] hits = Physics.RaycastAll(ray, attackRange);

        foreach (RaycastHit hit in hits)
        {
            if (hit.collider.gameObject == gameObject)
                continue;

            Enemy enemyScript = hit.collider.GetComponent<Enemy>();
            if (enemyScript != null)
            {
                enemyScript.TakeDamage(25);
            }
        }

        Debug.DrawRay(transform.position + Vector3.up * 0.5f, lastFacingDirection * attackRange, Color.red, 0.2f);
    }

    public void SetMobileMove(Vector2 input)
    {
        mobileMoveInput = Vector2.ClampMagnitude(input, 1f);
    }

    public void RequestAttack()
    {
        attackRequested = true;
    }
}
```

Attach PlayerController to the Player object.

## Step 2: CameraFollow.cs

Create Assets/Scripts/Player/CameraFollow.cs and paste:

```csharp
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    public Transform player;
    public Vector3 offset = new Vector3(0, 12, -8);
    public float smoothSpeed = 0.3f;

    public float minX = -45f;
    public float maxX = 45f;
    public float minZ = -45f;
    public float maxZ = 45f;

    void Start()
    {
        if (player == null)
            player = GameObject.FindGameObjectWithTag("Player")?.transform;
    }

    void LateUpdate()
    {
        if (player == null)
            return;

        Vector3 desiredPosition = player.position + offset;
        desiredPosition.x = Mathf.Clamp(desiredPosition.x, minX, maxX);
        desiredPosition.z = Mathf.Clamp(desiredPosition.z, minZ, maxZ);

        transform.position = Vector3.Lerp(transform.position, desiredPosition, smoothSpeed);
        transform.LookAt(player.position + Vector3.up * 1.5f);
    }
}
```

Attach to Main Camera and assign the Player.

## Step 3: SimpleTouchInput.cs

Create Assets/Scripts/Utilities/SimpleTouchInput.cs and paste:

```csharp
using UnityEngine;

public class SimpleTouchInput : MonoBehaviour
{
    public PlayerController playerController;
    public float swipeSensitivity = 0.015f;
    public float deadZone = 0.05f;

    private Vector2 lastTouchPosition = Vector2.zero;
    private int activeFingerId = -1;

    void Update()
    {
        if (playerController == null)
            return;

        if (Input.touchCount == 0)
        {
            playerController.SetMobileMove(Vector2.zero);
            activeFingerId = -1;
            return;
        }

        for (int i = 0; i < Input.touchCount; i++)
        {
            Touch touch = Input.GetTouch(i);

            if (activeFingerId == -1 || touch.fingerId == activeFingerId)
            {
                activeFingerId = touch.fingerId;

                if (touch.phase == TouchPhase.Began)
                {
                    lastTouchPosition = touch.position;
                }
                else if (touch.phase == TouchPhase.Moved || touch.phase == TouchPhase.Stationary)
                {
                    Vector2 delta = (touch.position - lastTouchPosition) * swipeSensitivity;
                    Vector2 moveInput = Vector2.ClampMagnitude(delta, 1f);

                    if (moveInput.sqrMagnitude < deadZone * deadZone)
                        moveInput = Vector2.zero;

                    playerController.SetMobileMove(moveInput);
                }
                else if (touch.phase == TouchPhase.Ended || touch.phase == TouchPhase.Canceled)
                {
                    playerController.SetMobileMove(Vector2.zero);
                    activeFingerId = -1;
                    playerController.RequestAttack();
                }
            }
        }
    }
}
```

Add SimpleTouchInput to an empty object named MobileInput and assign the PlayerController.

Next: 06_AI_Enemies.md