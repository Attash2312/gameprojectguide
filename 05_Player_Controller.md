# 05 - PLAYER CONTROLLER: Movement & Camera System

## 📋 OVERVIEW

In this section, you'll implement:
- ✅ WASD keyboard movement
- ✅ Touch joystick (mobile)
- ✅ Physics-based movement
- ✅ Camera follow system
- ✅ Attack raycasting

---

## 🎮 STEP 1: CREATE PLAYER MOVEMENT SCRIPT

### 1.1 Create Script File
1. In **Project** window, navigate to `Assets/Scripts/Player/`
2. Right-click → **Create → C# Script**
3. Name: `PlayerController.cs`
4. Double-click to open in code editor

### 1.2 Write PlayerController Script

**DELETE any existing code and paste this complete script:**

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
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                targetRotation,
                Time.deltaTime * 10f
            );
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
                Debug.Log("Hit enemy: " + hit.collider.name);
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

    public Vector3 GetPosition()
    {
        return transform.position;
    }

    public Vector3 GetLastFacingDirection()
    {
        return lastFacingDirection;
    }
}
```

**Mobile setup**:
1. Add `SimpleTouchInput` to an empty object (e.g., `MobileInput`)
2. Assign the Player object to **Player Controller**
3. On the PlayerController component, set **Allow Keyboard Input** to **false** for mobile builds

### 1.3 Attach Script to Player
1. In **Hierarchy**, select **Player**
2. In **Inspector** → **Add Component**
3. Drag `PlayerController.cs` script or search and select it
4. Script will now be attached

### 1.4 Configure Script in Inspector
Select **Player** → In **Inspector**, you'll see the script settings:
- **Move Speed**: 10 (keep default)
- **Sprint Speed**: 15 (not used yet)
- **Attack Range**: 2
- **Attack Cooldown**: 0.5

---

## 📷 STEP 2: CREATE CAMERA FOLLOW SCRIPT

### 2.1 Create Camera Script
1. In `Assets/Scripts/Player/`, create new script: `CameraFollow.cs`
2. Paste this complete code:

```csharp
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    [Header("Target")]
    public Transform player;
    
    [Header("Offset")]
    public Vector3 offset = new Vector3(0, 12, -8);
    
    [Header("Smoothing")]
    public float smoothSpeed = 0.3f;
    
    [Header("Bounds")]
    public float minX = -45f;
    public float maxX = 45f;
    public float minZ = -45f;
    public float maxZ = 45f;
    public float minY = 5f;
    public float maxY = 20f;

    void Start()
    {
        if (player == null)
        {
            player = GameObject.FindGameObjectWithTag("Player")?.transform;
        }
    }

    void LateUpdate()
    {
        if (player == null)
            return;

        // Target position
        Vector3 desiredPosition = player.position + offset;

        // Clamp camera position within bounds
        desiredPosition.x = Mathf.Clamp(desiredPosition.x, minX, maxX);
        desiredPosition.y = Mathf.Clamp(desiredPosition.y, minY, maxY);
        desiredPosition.z = Mathf.Clamp(desiredPosition.z, minZ, maxZ);

        // Smooth transition
        Vector3 smoothedPosition = Vector3.Lerp(
            transform.position,
            desiredPosition,
            smoothSpeed
        );

        transform.position = smoothedPosition;

        // Always look at player
        transform.LookAt(player.position + Vector3.up * 1.5f);
    }
}
```

### 2.2 Attach Camera Script
1. Select **Main Camera** in Hierarchy
2. **Add Component** → `CameraFollow.cs`
3. In **Inspector**:
   - **Player**: Drag Player object here
   - **Offset**: Keep (0, 12, -8)
   - **Smooth Speed**: 0.3

---

## 🏷️ STEP 3: ADD PLAYER TAG

### 3.1 Tag the Player
1. Select **Player** in Hierarchy
2. In **Inspector** top → **Tag** dropdown (says "Untagged")
3. Select **"Add Tag..."**
4. Click **"+"** button
5. Type: `Player`
6. Save and select the Player tag on your Player object

---

## 🎭 STEP 4: SETUP ANIMATOR

### 4.1 Create Animator Controller
1. In **Project** → `Assets/Characters/Animations/`
2. Right-click → **Create → Animator Controller**
3. Name: `PlayerAnimator`

### 4.2 Configure Animator
1. Double-click `PlayerAnimator` to open
2. In the **Animator** window (opens as new tab):
   - You should see empty workspace
3. In **Project** → `Assets/Characters/Animations/`:
   - Select **"Idle"** animation file
   - Drag into Animator window
   - This becomes the default state (shown in orange)

### 4.3 Add Transitions
1. Right-click on **Idle** state → **Make Transition** → select and drag to create line
2. Click the arrow from Idle
3. In **Inspector** → **Conditions**: Click **"+"**
4. Add condition: **isRunning** (bool) = true

5. Create another transition (Idle → Running)
   - Set condition: isRunning = false

---

## ⚙️ STEP 5: ASSIGN ANIMATOR TO PLAYER

### 5.1 Attach Animator Controller
1. Select **Player** in Hierarchy
2. Find the **Animator** component (should already exist on imported model)
3. In **Controller** field, drag `PlayerAnimator` controller
4. Or: **"Assets/Characters/Animations/PlayerAnimator.controller"**

### 5.2 Verify Animation Setup
1. Select **Player**
2. Check **Animator** component:
   - **Controller**: PlayerAnimator (assigned)
   - **Avatar**: Should show imported avatar
   - **Apply Root Motion**: **UNCHECK** (we use Rigidbody instead)

---

## 🎮 STEP 6: TEST PLAYER MOVEMENT

### 6.1 Test in Editor
1. Press **Play**
2. Try moving with **WASD** keys
3. Press **Spacebar** to attack
4. Camera should follow smoothly

### 6.2 Debug Issues

**Character won't move**:
- Check Rigidbody is not kinematic
- Check collider is on root object
- Check PlayerController is attached

**Camera clips through walls**:
- Adjust offset values
- Increase bounds ranges

**Animation not playing**:
- Make sure Animator Controller is assigned
- Check animations are imported correctly
- Verify "Apply Root Motion" is unchecked

---

## 📱 STEP 7: TOUCH INPUT SUPPORT (Optional)

If you want mobile touch support without extra assets, add this complete script as `SimpleTouchInput.cs`:

```csharp
using UnityEngine;

public class SimpleTouchInput : MonoBehaviour
{
    [Header("References")]
    public PlayerController playerController;

    [Header("Controls")]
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

                    // Quick tap triggers attack
                    playerController.RequestAttack();
                }
            }
        }
    }
}
```

---

## ✅ COMPLETION CHECKLIST

- ✅ PlayerController script created and attached
- ✅ CameraFollow script created and attached
- ✅ Player tagged as "Player"
- ✅ Animator Controller created
- ✅ Animations assigned to controller
- ✅ WASD movement works
- ✅ Spacebar attack works
- ✅ Camera follows smoothly
- ✅ Can see attack raycasts in debug

---

## 🎯 MOVEMENT CONTROLS

| Control | Action |
|---------|--------|
| **W** | Move Forward |
| **A** | Move Left |
| **S** | Move Backward |
| **D** | Move Right |
| **Spacebar** | Attack (raycast) |
| **Diagonal WASD** | Diagonal movement |

---

## ⚡ MOVEMENT PARAMETERS

In the scripts, you can adjust:
- `moveSpeed = 10` - How fast player moves
- `attackRange = 2` - Distance of attack
- `attackCooldown = 0.5` - Delay between attacks
- `offset` in CameraFollow - Camera distance from player

---

## 📝 NEXT STEPS

1. Go to `06_AI_Enemies.md` - Create enemy AI with NavMesh
2. Then `07_Gameplay_Systems.md` - Add spawning and scoring

---

**Your player is now fully functional! Ready for enemies next.** 🎮
