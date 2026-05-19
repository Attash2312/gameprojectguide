# 10 - Coroutines (IEnumerators)

Coroutines spread work over time without blocking the game loop.

## Example in this Project

SpawnManager uses coroutines to spawn enemies and coins with delays.

```csharp
IEnumerator SpawnEnemyRoutine()
{
    while (isSpawning)
    {
        yield return new WaitForSeconds(currentSpawnRate);
        SpawnEnemy();
    }
}
```

Key points:
- IEnumerator methods can yield and resume
- WaitForSeconds delays work
- Useful for spawn cycles and cooldowns

Next: 11_UI_Design.md