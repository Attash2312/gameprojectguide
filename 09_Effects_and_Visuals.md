# 09 - Effects and Visuals (URP)

This section uses Unity Particle System and URP materials. No external VFX packs are required.

## Step 1: Hit Particle

1. Create empty GameObject ParticleFX_Hit
2. Add Particle System
3. Configure:
   - Duration: 0.5
   - Looping: off
   - Emission Rate: 20
   - Shape: Sphere, radius 0.3
   - Color over lifetime: orange to transparent
   - Size over lifetime: shrink
4. Save prefab in Assets/Particle Systems

## Step 2: Coin Collect Particle

1. Create ParticleFX_CoinCollect
2. Duration 0.8, Looping off
3. Emission 30, Shape radius 0.5
4. Color: yellow to transparent
5. Save prefab

## Step 3: Death Particle

1. Create ParticleFX_Death
2. Duration 1.5, Looping off
3. Emission 50, Shape radius 1
4. Velocity over lifetime: random outward
5. Save prefab

## Step 4: Skybox (Asset Store)

1. Window > Rendering > Lighting
2. Assign AllSky material
3. Camera Background Type: Skybox

## Step 5: URP Materials

Create URP Lit materials:
- Mat_Ground: green, smoothness 0.6
- Mat_Boundary: brown, smoothness 0.4
- Mat_Coin: gold, metallic 0.8, smoothness 0.9
- Mat_Enemy: red, metallic 0.2, smoothness 0.5

## Step 6: Damage Flash

1. Create UI Image named DamageFlash
2. Stretch to full screen, red with alpha
3. Assign to PlayerHealth.damageFlash

## Step 7: Mobile Performance Budget

- Enemies alive: 3 max
- Particle Max Particles: 80-120
- Shadows: Hard only
- Textures: 1024 max size
- One directional light
- MSAA 2x

Next: 10_Coroutines.md