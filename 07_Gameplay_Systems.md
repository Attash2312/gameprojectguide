# 07 - Gameplay Systems

This section adds the game manager, spawning, UI updates, and coin collection.

## GameManager.cs

Create Assets/Scripts/Managers/GameManager.cs and paste:

```csharp
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private bool isGameActive = true;
    private float gameStartTime;

    private int currentScore = 0;
    private int coinsCollected = 0;
    private int enemiesDefeated = 0;

    public SpawnManager spawnManager;
    public UIManager uiManager;

    void Awake()
    {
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

        if (spawnManager == null)
            spawnManager = FindObjectOfType<SpawnManager>();
        if (uiManager == null)
            uiManager = FindObjectOfType<UIManager>();
    }

    void Update()
    {
        if (!isGameActive)
            return;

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

    public void OnEnemyDefeated(int scoreAmount = 100)
    {
        if (!isGameActive)
            return;

        enemiesDefeated++;
        AddScore(scoreAmount);
    }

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
    }

    public void GameOver()
    {
        isGameActive = false;

        if (spawnManager != null)
            spawnManager.StopSpawning();

        if (uiManager != null)
            uiManager.ShowGameOver(currentScore, enemiesDefeated, coinsCollected);
    }

    public float GetGameDuration()
    {
        return Time.time - gameStartTime;
    }
}
```

## SpawnManager.cs

Create Assets/Scripts/Managers/SpawnManager.cs and paste:

```csharp
using UnityEngine;
using System.Collections;

public class SpawnManager : MonoBehaviour
{
    public GameObject enemyPrefab;
    public GameObject coinPrefab;
    public Transform spawnPointsParent;

    public float initialSpawnRate = 5f;
    public int maxEnemiesPerWave = 1;
    public float waveDuration = 30f;

    private Transform[] spawnPoints;
    private float currentSpawnRate;
    private int currentWave = 1;
    private int currentEnemyCount = 0;
    private int totalEnemiesSpawned = 0;
    private bool isSpawning = true;

    void Start()
    {
        if (spawnPointsParent != null)
        {
            spawnPoints = spawnPointsParent.GetComponentsInChildren<Transform>();
            System.Array.Resize(ref spawnPoints, spawnPoints.Length - 1);
        }

        currentSpawnRate = initialSpawnRate;

        StartCoroutine(SpawnEnemyRoutine());
        StartCoroutine(SpawnCoinRoutine());
        StartCoroutine(WaveProgressionRoutine());
    }

    IEnumerator SpawnEnemyRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(currentSpawnRate);
            if (currentEnemyCount < maxEnemiesPerWave)
                SpawnEnemy();
        }
    }

    IEnumerator SpawnCoinRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(3f);
            SpawnCoin();
        }
    }

    IEnumerator WaveProgressionRoutine()
    {
        while (isSpawning)
        {
            yield return new WaitForSeconds(waveDuration);
            ProgressToNextWave();
        }
    }

    void SpawnEnemy()
    {
        if (spawnPoints == null || spawnPoints.Length == 0)
            return;

        Transform spawnPoint = spawnPoints[Random.Range(0, spawnPoints.Length)];
        GameObject newEnemy = Instantiate(enemyPrefab, spawnPoint.position, Quaternion.identity);

        currentEnemyCount++;
        totalEnemiesSpawned++;
        newEnemy.name = "Enemy_" + totalEnemiesSpawned;

        Enemy enemyScript = newEnemy.GetComponent<Enemy>();
        if (enemyScript != null)
            StartCoroutine(TrackEnemyDeath(enemyScript));
    }

    void SpawnCoin()
    {
        if (spawnPoints == null || spawnPoints.Length == 0 || coinPrefab == null)
            return;

        Transform spawnPoint = spawnPoints[Random.Range(0, spawnPoints.Length)];
        Vector3 spawnPos = spawnPoint.position + Vector3.up * 1f;
        Instantiate(coinPrefab, spawnPos, Quaternion.identity);
    }

    void ProgressToNextWave()
    {
        currentWave++;
        maxEnemiesPerWave = Mathf.Min(currentWave, 3);
        currentSpawnRate = initialSpawnRate / (1f + currentWave * 0.2f);
    }

    IEnumerator TrackEnemyDeath(Enemy enemy)
    {
        while (!enemy.IsDead())
            yield return null;

        currentEnemyCount--;
        GameManager.Instance.OnEnemyDefeated(100);
    }

    public void StopSpawning()
    {
        isSpawning = false;
    }

    public int GetCurrentWave()
    {
        return currentWave;
    }

    public int GetAliveEnemyCount()
    {
        return currentEnemyCount;
    }
}
```

## CoinCollector.cs

Create Assets/Scripts/Utilities/CoinCollector.cs and paste:

```csharp
using UnityEngine;

public class CoinCollector : MonoBehaviour
{
    public ParticleSystem collectParticle;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            if (collectParticle != null)
                Instantiate(collectParticle, transform.position, Quaternion.identity);

            GameManager.Instance.OnCoinCollected(50);
            Destroy(gameObject);
        }
    }
}
```

## UIManager.cs

Create Assets/Scripts/UI/UIManager.cs and paste:

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class UIManager : MonoBehaviour
{
    public TextMeshProUGUI scoreText;
    public TextMeshProUGUI timerText;
    public TextMeshProUGUI waveText;
    public TextMeshProUGUI enemyCountText;

    public GameObject gameOverPanel;
    public TextMeshProUGUI finalScoreText;
    public TextMeshProUGUI statsText;
    public Button restartButton;

    void Start()
    {
        if (gameOverPanel != null)
            gameOverPanel.SetActive(false);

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

        string stats = "Enemies Defeated: " + enemiesDefeated + "\n" +
                       "Coins Collected: " + coinsCollected + "\n" +
                       "Duration: " + GameManager.Instance.GetGameDuration().ToString("F1") + "s";

        if (statsText != null)
            statsText.text = stats;
    }

    void RestartGame()
    {
        UnityEngine.SceneManagement.SceneManager.LoadScene(
            UnityEngine.SceneManagement.SceneManager.GetActiveScene().name
        );
    }
}
```

Next: 08_Animations.md