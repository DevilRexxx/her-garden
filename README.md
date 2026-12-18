<div align="center">

# 🌸 Her Garden

<h3><em>"she loves flowers... so I coded her a garden that never wilts"</em></h3>

<p>
  An interactive 3D WebGL botanical meadow &amp; cinematic twilight experience built with <strong>Three.js</strong>, custom <strong>GLSL shaders</strong>, <strong>200,000 instanced blades of grass</strong>, <strong>19,800+ procedural day/night flowers</strong>, and a swarm of glowing fireflies that spell <em>"for you"</em> beneath a rising moon.
</p>

<p>
  <img src="https://img.shields.io/badge/THREE.JS-r160-black?style=for-the-badge&logo=threedotjs" alt="Three.js r160" />
  <img src="https://img.shields.io/badge/WEBGL-CUSTOM%20GLSL-blueviolet?style=for-the-badge" alt="WebGL Custom GLSL" />
  <img src="https://img.shields.io/badge/GRASS-200K%20BLADES-2d8a4e?style=for-the-badge" alt="200K Grass Blades" />
  <img src="https://img.shields.io/badge/FLOWERS-19.8K%20DAY%2FNIGHT-e84a7f?style=for-the-badge" alt="19.8K Flowers" />
</p>

<p>
  <img src="https://img.shields.io/badge/Zero%20Build-Single%20HTML-10b981?style=flat-square" alt="Zero Build" />
  <img src="https://img.shields.io/badge/Post--Processing-UnrealBloomPass-f59e0b?style=flat-square" alt="UnrealBloomPass" />
  <img src="https://img.shields.io/badge/GitHub%20Pages-Live-2563eb?style=flat-square" alt="GitHub Pages Live" />
</p>

<p>
  <a href="https://devilrexxx.github.io/her-garden/"><strong>🌿 Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DevilRexxx/her-garden"><strong>Repository</strong></a>
  &nbsp;·&nbsp;
  <a href="https://devilrexxx.github.io/her-garden/?to=for%20you"><strong>Personalize (<code>?to=</code>)</strong></a>
</p>

</div>

---

## ✨ Cinematic Journey (`18:35` → `21:00`)

The experience unfolds across four continuous acts synchronized with a real-time atmospheric clock (`18:37 ☀` → `21:00 ☾`):

| Act | Time | What Happens |
| --- | --- | --- |
| **1. Spiral Descent** | `18:35 – 18:50` | Camera spirals smoothly down from high above the golden-hour valley while the poetic title fades into the meadow. |
| **2. Walk & Bouquet Orbit** | `18:50 – 19:43` | Glides low through swaying grass tufts and circles a dense centerpiece wildflower bouquet of roses, peonies, marigolds, lilies, cosmos, and ferns. |
| **3. Dusk & Bioluminescence** | `19:43 – 20:20` | The sky shifts from warm apricot sunset to starry midnight as a full moon rises; every flower transitions at its own staggered seed moment into its glowing night twin. |
| **4. Firefly Sky Reveal** | `20:20 – 21:00` | Hundreds of fireflies rise with curl-noise trails from the meadow and land along `Great Vibes` calligraphy &amp; parametric heart curves (`"for you"`). |

---

## 🌺 Technical Highlights

### 🌿 200,000 Instanced Blades of Grass
- Rendered in a **single `InstancedBufferGeometry` draw call** (`200,000` blades on desktop, `130,000` adaptive on mobile) grown in organic tufts.
- Each blade carries randomized height, curl/lean factor, wind phase, and palette (`fresh green`, `yellowGreen`, `straw`).
- Custom vertex wind waves + root-to-tip ambient occlusion and golden-hour rim lighting.

### 🌷 19,800+ Real 3D Flowers with Glowing Night Twins
- Zero external image dependencies — a **`2048 × 2048` procedural botanical texture atlas** (`atlasDay` + `atlasNight`) is painted onto offscreen canvases at startup across **16 botanical tiles**:
  - Crimson Velvet Rose, Blush Pink Rose, Coral-Pink Peony, Saffron Marigold
  - Pink Lotus, White Stargazer Lily, Magenta Cosmos, Crimson Cosmos
  - Periwinkle Star Flower, Golden Sun-Poppy, Creamy Peach Rose, Violet Hydrangea
  - Purple Lavender &amp; Rose Delphinium Spikes, plus Arching Botanical Ferns
- **1,800** full-detail stemmed hero &amp; foreground blooms + **18,000** dense valley patchwork flower drifts (`12,000` adaptive on mobile) blanketing the rolling hills all the way to the horizon.
- Every flower carries a unique `vSeed` so its dusk-to-night bioluminescent bloom unfolds organically rather than all at once:
  ```glsl
  float k = smoothstep(0.0, 1.0, (uNight - 0.15 - vSeed * 0.45) / 0.33);
  vec3 col = mix(dayCol, nightBoost, k);
  ```

### 🌙 Procedural Sky Dome, Stars & Rising Moon
- Analytical GLSL sky transitions smoothly across `goldenSky` → `sunsetSky` → `nightSky`.
- Dual-grid twinkling starfield (`floor(dir * 320.0)` and `520.0`), atmospheric horizon mist, sinking sun glow, and a rising full moon with soft lunar bloom.

### ✨ Firefly Trail & Calligraphy Engine
- Samples `"for you"` directly from `220px Great Vibes` on an offscreen `<canvas>` alongside 6 parametric heart curves (`heartCurve(64)`) and 420 ambient meadow fireflies.
- Multi-segment GPU particle trails interpolate along `wander(t) → curl(t) → target` and shimmer softly through `UnrealBloomPass`.

---

## 🎮 Controls & Personalization

- **Replay (`↻ Replay`)**: Restart the full 21.5-second cinematic sequence from the aerial spiral.
- **Time Presets (`18:37`, `19:26`, `21:00`)**: Jump straight to Golden Hour, Sunset, or Starry Night.
- **Explore Mode (`Explore` or drag anywhere after intro)**: Orbit, pan, and zoom freely around the bouquet and sky message with `OrbitControls`.
- **Custom Sky Message**: Append `?to=your+message` to the URL to have the fireflies write any name or short note in the night sky:
  ```text
  https://devilrexxx.github.io/her-garden/?to=always%20yours
  ```

---

## 🛠️ Tech Stack

| Technology | Role |
| --- | --- |
| **HTML5 / CSS3** | Minimalist cinematic overlay, glassmorphic controls, responsive viewport |
| **JavaScript (ES Modules)** | Procedural botanical canvas atlases, timeline choreography, text sampling |
| **Three.js `r160`** | Scene graph, `InstancedBufferGeometry`, `OrbitControls`, `EffectComposer` |
| **Custom GLSL Shaders** | Sky dome, rolling meadow carpet, grass wind, day/night flower morph, firefly curl trails |
| **UnrealBloomPass** | Dynamic dusk-to-night bioluminescent glow |

---

## 🚀 Run Locally

Because the project uses native ES modules and an import map, serve it over a local HTTP server:

```bash
# 1. Clone the repository
git clone https://github.com/DevilRexxx/her-garden.git
cd her-garden

# 2. Start any static server
npx serve .
# or with Python:
python3 -m http.server 8080
```

Then open the local URL in any modern WebGL-enabled browser.

---

<p align="center">
  <em><code>garden.neverWilts = true;</code></em> 🌸
</p>
