# 01 - Project Overview: Zombie Arena (URP)

## Game Concept

Zombie Arena is a third-person survival game. The player fights off zombies in a small arena, collects coins for score, and survives as long as possible. The game is designed for mobile performance and uses simple URP materials and Particle System effects.

Target platforms:
- Android (primary)
- Windows (testing)

## Gameplay Loop

1. Player spawns in the arena.
2. Enemies spawn at random points over time.
3. Player moves, attacks with raycast, and collects coins.
4. Enemy AI uses NavMesh to chase the player.
5. Player takes damage and can die.
6. Game Over screen shows final score and stats.

## Performance Goals (Mobile)

- Max enemies alive: 3
- Textures: 1024 max size for most assets
- One directional light
- No post-processing
- MSAA 2x

## Requirements Mapping

1. Random spawning and instantiation: SpawnManager uses Random.Range and Instantiate
2. Asset imports from Unity Asset Store: Skybox and environment packs imported
3. Viewport responsive screen: Canvas Scaler set to Scale with Screen Size
4. Anchor-based scaling: HUD elements anchored to corners
5. Raycasting: Player attack raycast and enemy detection raycast
6. Mixamo characters and animations: Player and zombies imported from Mixamo
7. GameObject animations: Animator controllers with idle/run/attack/hit/death
8. Texturing and materials: URP Lit materials for ground, walls, coins
9. Skybox and Particle System: AllSky skybox plus hit/coin/death particles
10. Mouse and touch controls: Keyboard/mouse + SimpleTouchInput
11. AI navigation: NavMeshAgent + baked NavMesh
12. Rigidbody physics, bouncing and colliders: Player and arena colliders, Rigidbody movement
13. IEnumerators: Coroutines for spawning and wave progression

## Folder Structure Summary

We use a simple structure under Assets:

- _Scenes
- Characters
- Materials
- Textures
- Prefabs
- Scripts
- Skyboxes
- Particle Systems
- Audio

Next: 02_Project_Setup.md