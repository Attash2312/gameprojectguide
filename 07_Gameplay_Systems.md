# 07 - GAMEPLAY SYSTEMS: Spawning, Scoring & Game Flow

## 📋 OVERVIEW

In this section, you'll create:
- ✅ Spawn manager (random enemy spawning)
- ✅ Coin spawning system
- ✅ Score tracking
- ✅ Game manager (flow control)
- ✅ Wave difficulty progression

---

## 🎮 STEP 1: CREATE GAME MANAGER

### 1.1 Create Game Manager Script
1. In **Project** → `Assets/Scripts/Managers/`
2. Create: `GameManager.cs`

**Paste this complete code:**

```csharp
using UnityEngine;

public class GameManager : MonoBehaviour
{
    // Singleton pattern - access from anywhere with GameManager.Instance
    public static GameManager Instance { get; private set; }

    [Header("Game State")]
    private bool isGameActive = true;
    private float gameStartTime;
    
    [Header("Scoring")]
    private int currentScore = 0;
    private int coinsCollected = 0;
    private int enemiesDefeated = 0;
    
    [Header("References")]
    public SpawnManager spawnManager;
    public UIManager uiManager;
    
    void Awake()
    {
        // Singleton setup
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
    }

    void Start()
    {
        gameStartTime = Time.time;
        
        // Find managers if not assigned
        if (spawnManager == null)
            spawnManager = FindObjectOfType<SpawnManager>();
        if (uiManager == null)
            uiManager = FindObjectOfType<UIManager>();

        if (spawnManager == null)
            Debug.LogError("SpawnManager not found in scene!");
        if (uiManager == null)
            Debug.LogError("UIManager not found in scene!");
    }

    void Update()
    {
        if (isGameActive)
        {
            float elapsedTime = Time.time - gameStartTime;

            if (uiManager != null)
            {
                uiManager.UpdateTimer(elapsedTime);
                uiManager.UpdateScore(currentScore);

                if (spawnManager != null)
                {
                    uiManager.UpdateWave(spawnManager.GetCurrentWave());
                    uiManager.UpdateEnemyCount(spawnManager.GetAliveEnemyCount());
                }
            }
        }
    }

    // Called when enemy dies
    public void OnEnemyDefeated(int scoreAmount = 100)
    {
        if (!isGameActive)
            return;

        enemiesDefeated++;
        AddScore(scoreAmount);
    }

    // Called when coin collected
    public void OnCoinCollected(int coinValue = 50)
    {
        if (!isGameActive)
            return;

        coinsCollected++;
        AddScore(coinValue);
    }

    void AddScore(int amount)
    {
        currentScore += amount;
        Debug.Log("Score: " + currentScore);
    }

    // Called when player dies
    public void GameOver()
    {
        isGameActive = false;
        
        if (spawnManager != null)
            spawnManager.StopSpawning();

        if (uiManager != null)
            uiManager.ShowGameOver(currentScore, enemiesDefeated, coinsCollected);

        Debug.Log("GAME OVER - Final Score: " + currentScore);
    }

    // Getters
    public bool IsGameActive()
    {
        return isGameActive;
    }

    public int GetScore()
    {
        return currentScore;
    }

    public int GetCoinsCollected()
    {
        return coinsCollected;
    }

    public int GetEnemiesDefeated()
    {
        return enemiesDefeated;
    }

    public float GetGameDuration()
    {
        return Time.time - gameStartTime;
    }
}
```

### 1.2 Attach GameManager to Scene
1. In **Hierarchy**, right-click → **Create Empty**
2. Name: `_GameManager`
3. **Add Component** → Attach `GameManager.cs`

---

## 🌊 STEP 2: CREATE SPAWN MANAGER

### 2.1 Create SpawnManager Script
1. In **Project** → `Assets/Scripts/Managers/`
2. Create: `SpawnManager.cs`

**Paste this code:**

```csharp
using UnityEngine;
using System.Collections;

public class SpawnManager : MonoBehaviour
{
    [Header("References")]
    public GameObject enemyPrefab;
    public GameObject coinPrefab;
    public Transform spawnPointsParent;
    
    [Header("Spawn Settings")]
    public float initialSpawnRate = 5f;  // Seconds between enemy spawns
    private float currentSpawnRate;
    
    public int maxEnemiesPerWave = 1;
    private int currentEnemyCount = 0;
    
    public int coinsToSpawn = 3;
    
    [Header("Wave Settings")]
    private int currentWave = 1;
    private float waveTimer = 0f;
    public float waveDuration = 30f;
    
    [Header("Spawn Points")]
    private Transform[] spawnPoints;
    
    private bool isSpawning = true;
    private int totalEnemiesSpawned = 0;

    void Start()
    {
        // Get all spawn points
        if (spawnPointsParent != null)
        {
            spawnPoints = spawnPointsParent.GetComponentsInChildren<Transform>();
            // Remove parent itself (first element)
            System.Array.Resize(ref spawnPoints, spawnPoints.Length - 1);
        }

        if (spawnPoints.Length == 0)
            Debug.LogError("No spawn points found!");

        if (enemyPrefab == null)
            Debug.LogError("Enemy prefab not assigned!");

        currentSpawnRate = initialSpawnRate;

        // Start spawning coroutine
        StartCoroutine(SpawnEnemyRoutine());
        StartCoroutine(SpawnCoinRoutine());
        StartCoroutine(WaveProgressionRoutine());
    }

    // Coroutine for enemy spawning (demonstrates IEnumerator)
    IEnumerator SpawnEnemyRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(currentSpawnRate);

            if (currentEnemyCount < maxEnemiesPerWave && isSpawning)
            {
                SpawnEnemy();
            }
        }
    }

    // Coroutine for coin spawning
    IEnumerator SpawnCoinRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(3f);

            if (isSpawning)
            {
                SpawnCoin();
            }
        }
    }

    // Coroutine for wave progression (difficulty increase)
    IEnumerator WaveProgressionRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(waveDuration);

            if (isSpawning)
            {
                ProgressToNextWave();
            }
        }
    }

    void SpawnEnemy()
    {
        if (spawnPoints.Length == 0)
            return;

        // Random spawn point
        Transform spawnPoint = spawnPoints[Random.Range(0, spawnPoints.Length)];

        // Spawn enemy
        GameObject newEnemy = Instantiate(
            enemyPrefab,
            spawnPoint.position,
            Quaternion.identity
        );

        currentEnemyCount++;
        totalEnemiesSpawned++;

        // Tag enemy for tracking
        newEnemy.name = "Enemy_" + totalEnemiesSpawned;

        Debug.Log("Enemy spawned: " + newEnemy.name + " (Total: " + totalEnemiesSpawned + ")");

        // Destroy tracking when enemy dies
        Enemy enemyScript = newEnemy.GetComponent<Enemy>();
        if (enemyScript != null)
        {
            StartCoroutine(TrackEnemyDeath(enemyScript));
        }
    }

    void SpawnCoin()
    {
        if (spawnPoints.Length == 0 || coinPrefab == null)
            return;

        // Random spawn point
        Transform spawnPoint = spawnPoints[Random.Range(0, spawnPoints.Length)];
        
        // Offset above ground
        Vector3 spawnPos = spawnPoint.position + Vector3.up * 1f;

        GameObject newCoin = Instantiate(
            coinPrefab,
            spawnPos,
            Quaternion.identity
        );

        newCoin.name = "Coin_" + Random.Range(1000, 9999);
    }

    void ProgressToNextWave()
    {
        currentWave++;
        
        // Increase difficulty
        maxEnemiesPerWave = Mathf.Min(currentWave, 3);  // Max 3 enemies
        currentSpawnRate = initialSpawnRate / (1f + currentWave * 0.2f);  // Faster spawning

        Debug.Log("=== WAVE " + currentWave + " ===");
        Debug.Log("Max Enemies: " + maxEnemiesPerWave);
        Debug.Log("Spawn Rate: " + currentSpawnRate.ToString("F2"));
    }

    IEnumerator TrackEnemyDeath(Enemy enemy)
    {
        // Wait until enemy is dead
        while (!enemy.IsDead())
        {
            yield return null;
        }

        currentEnemyCount--;
        GameManager.Instance.OnEnemyDefeated(100);
    }

    public void StopSpawning()
    {
        isSpawning = false;
    }

    public int GetTotalEnemiesSpawned()
    {
        return totalEnemiesSpawned;
    }

    public int GetAliveEnemyCount()
    {
        return currentEnemyCount;
    }

    public int GetCurrentWave()
    {
        return currentWave;
    }
}
```

### 2.2 Attach SpawnManager to Scene
1. In **Hierarchy**, right-click → **Create Empty**
2. Name: `_SpawnManager`
3. **Add Component** → Attach `SpawnManager.cs`
4. In **Inspector**, assign:
   - **Enemy Prefab**: Drag Enemy_Mutant prefab
   - **Coin Prefab**: Drag Coin prefab (from earlier)
   - **Spawn Points Parent**: Drag SpawnPoints object

---

## 💰 STEP 3: COIN COLLECTION SYSTEM

### 3.1 Create CoinCollector Script
1. In **Project** → `Assets/Scripts/Utilities/`
2. Create: `CoinCollector.cs`

```csharp
using UnityEngine;

public class CoinCollector : MonoBehaviour
{
    [Header("Particle")]
    public ParticleSystem collectParticle;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            // Player collected coin
            Collect();
        }
    }

    void Collect()
    {
        // Spawn particle effect
        if (collectParticle != null)
        {
            Instantiate(collectParticle, transform.position, Quaternion.identity);
        }

        // Notify game manager
        GameManager.Instance.OnCoinCollected(50);

        Debug.Log("Coin collected!");

        // Destroy coin
        Destroy(gameObject);
    }
}
```

### 3.2 Attach to Coin Prefab
1. Select **Coin** prefab in `Assets/Prefabs/Coins/`
2. **Add Component** → Attach `CoinCollector.cs`
3. Make sure Coin has **Sphere Collider** with **"Is Trigger"** checked

---

## 🎮 STEP 4: CREATE UI MANAGER

### 4.1 Create UIManager Script
1. In **Project** → `Assets/Scripts/UI/`
2. Create: `UIManager.cs`

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class UIManager : MonoBehaviour
{
    [Header("HUD Elements")]
    public TextMeshProUGUI scoreText;
    public TextMeshProUGUI timerText;
    public TextMeshProUGUI waveText;
    public TextMeshProUGUI enemyCountText;
    
    [Header("Game Over Screen")]
    public GameObject gameOverPanel;
    public TextMeshProUGUI finalScoreText;
    public TextMeshProUGUI statsText;
    public Button restartButton;
    
    void Start()
    {
        // Hide game over panel initially
        if (gameOverPanel != null)
            gameOverPanel.SetActive(false);

        // Setup restart button
        if (restartButton != null)
            restartButton.onClick.AddListener(RestartGame);
    }

    public void UpdateScore(int score)
    {
        if (scoreText != null)
            scoreText.text = "Score: " + score.ToString("D6");
    }

    public void UpdateTimer(float seconds)
    {
        if (timerText != null)
        {
            int minutes = Mathf.FloorToInt(seconds / 60f);
            int secs = Mathf.FloorToInt(seconds % 60f);
            timerText.text = string.Format("Time: {0:00}:{1:00}", minutes, secs);
        }
    }

    public void UpdateWave(int waveNumber)
    {
        if (waveText != null)
            waveText.text = "Wave: " + waveNumber;
    }

    public void UpdateEnemyCount(int count)
    {
        if (enemyCountText != null)
            enemyCountText.text = "Enemies: " + count;
    }

    public void ShowGameOver(int finalScore, int enemiesDefeated, int coinsCollected)
    {
        if (gameOverPanel != null)
            gameOverPanel.SetActive(true);

        if (finalScoreText != null)
            finalScoreText.text = "FINAL SCORE\n" + finalScore.ToString("D6");

        string stats = $"Enemies Defeated: {enemiesDefeated}\n" +
                       $"Coins Collected: {coinsCollected}\n" +
                       $"Duration: {GameManager.Instance.GetGameDuration():F1}s";

        if (statsText != null)
            statsText.text = stats;
    }

    void RestartGame()
    {
        Time.timeScale = 1f;
        UnityEngine.SceneManagement.SceneManager.LoadScene(
            UnityEngine.SceneManagement.SceneManager.GetActiveScene().name
        );
    }
}
```

### 4.2 Attach UIManager to Scene
1. In **Hierarchy**, right-click → **Create Empty**
2. Name: `_UIManager`
3. **Add Component** → Attach `UIManager.cs`

---

## 🎨 STEP 5: CREATE UI CANVAS

### 5.1 Create Canvas
1. In **Hierarchy**, right-click → **UI → Canvas**
2. Name: `HUD_Canvas`
3. Set **Canvas Scaler**:
   - **UI Scale Mode**: Scale with Screen Size
   - **Reference Resolution**: 1920x1080

### 5.2 Add HUD Text Elements

**Score Text**:
1. Right-click Canvas → **UI → Text (TextMeshPro)**
2. Name: `ScoreText`
3. Position: (0, 0) - top left (set anchors to top-left)
4. Text: "Score: 000000"
5. Font Size: 36

**Timer Text**:
1. Duplicate ScoreText
2. Name: `TimerText`
3. Position: Slightly below ScoreText
4. Text: "Time: 00:00"

**Wave Text**:
1. Duplicate ScoreText
2. Name: `WaveText`
3. Position: Top right corner (set anchors to top-right)
4. Text: "Wave: 1"

### 5.3 Create Game Over Panel

1. In **Hierarchy**, right-click Canvas → **UI → Image**
2. Name: `GameOverPanel`
3. Set **Color**: Black (0, 0, 0) with Alpha=200
4. Set **Layout** to fill entire screen (anchor stretch)

5. Add children:
   - Text: "GAME OVER"
   - Text: "Final Score"
   - Button: "Restart"

### 5.4 Connect UI to UIManager
1. Select `_UIManager` in Hierarchy
2. In **Inspector**, in the UIManager script:
   - Drag ScoreText → **Score Text**
   - Drag TimerText → **Timer Text**
   - Drag GameOverPanel → **Game Over Panel**
   - Drag FinalScoreText → **Final Score Text**
   - Drag RestartButton → **Restart Button**

---

## ✅ COMPLETION CHECKLIST

- ✅ GameManager singleton created
- ✅ SpawnManager created (with coroutines)
- ✅ Enemy spawning works
- ✅ Coin spawning works
- ✅ Wave progression working
- ✅ CoinCollector script on coins
- ✅ UIManager created
- ✅ HUD Canvas with text elements
- ✅ Game Over screen created
- ✅ Restart button functional

---

## 🎮 TEST GAMEPLAY

1. Press **Play**
2. Enemies should spawn randomly
3. Coins should appear occasionally
4. Score should increase when collecting coins/defeating enemies
5. Timer should count up
6. Wave should increase every 30 seconds (difficulty up)
7. When player dies → Game Over screen appears
8. Click Restart to play again

---

## ⏰ COROUTINE EXPLANATION

The code demonstrates **IEnumerator** (coroutines):

```csharp
IEnumerator SpawnEnemyRoutine()
{
    while (isSpawning)
    {
        yield return new WaitForSeconds(5f);  // Wait 5 seconds
        
        if (currentEnemyCount < maxEnemiesPerWave)
        {
            SpawnEnemy();  // Spawn enemy after wait
        }
    }
}
```

**Key Points**:
- `IEnumerator` allows code to pause and resume
- `yield return` pauses execution
- `WaitForSeconds(5f)` waits 5 game seconds
- After wait, code continues from that point
- This runs every frame without blocking other code

---

## 📝 NEXT STEPS

1. Go to `08_Animations.md` - Fine-tune animation setup
2. Then `09_Effects_and_Visuals.md` - Add particles and polish

---

**Your game now has complete spawning, scoring, and game flow!** 🎉
