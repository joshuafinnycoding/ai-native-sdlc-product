# StreamHub Product Platforms

> **Template note:** Documents every platform you support and its specific technical constraints. The point is to make platform boundaries explicit *before* design or spec work, so a feature isn't designed for a surface it can't run on. Replace the example platforms with your own.

---

## Platform Tiers

`[FILL: group your platforms into tiers. The StreamHub example uses a screen-size classification.]`

| Tier | Platforms | Notes |
|---|---|---|
| Small Screen (Mobile) | `[FILL: e.g., Android, iOS, low-end Android, feature-phone OS]` | Highest volume; most constrained devices |
| Mid Range | `[FILL: e.g., tablet, laptop/web, automotive]` | |
| Large Screen (TV) | `[FILL: e.g., Android TV, web-based smart TVs, streaming sticks]` | Highest engagement |
| Futuristic | `[FILL: e.g., VR / spatial]` | Low volume; strategic presence |

---

## Per-Platform Constraints

For each platform, document the constraints that affect what can be built. Example below — repeat per platform.

### `[FILL: Platform Name, e.g. Entry-Level Mobile]`

- **Rendering / UI**: `[FILL: e.g., limited animation budget, no WebGL, constrained memory]`
- **Network**: `[FILL: e.g., must function on unstable 2G/3G, aggressive caching required]`
- **Playback**: `[FILL: supported codecs, DRM level, max resolution]`
- **Input**: `[FILL: touch / D-pad / remote / voice]`
- **Hard limits**: `[FILL: anything a feature MUST respect — e.g., max payload size, no background processing]`
- **Graceful degradation expectations**: `[FILL: what this platform falls back to when a feature can't be fully supported]`

### `[FILL: Platform Name, e.g. Smart TV (Web-based)]`

- **Rendering / UI**: `[FILL]`
- **Network**: `[FILL]`
- **Playback**: `[FILL]`
- **Input**: `[FILL]`
- **Hard limits**: `[FILL]`
- **Graceful degradation expectations**: `[FILL]`

---

## Cross-Platform Feature Matrix

`[FILL: a matrix of which capabilities are available on which platforms, so specs can quickly check feasibility.]`

| Capability | Mobile | Web | TV | Notes |
|---|---|---|---|---|
| `[FILL]` | ✅ / ⚠️ / ❌ | | | |

---

> **How AI agents use this:** Before a spec proposes a feature, it should check this document. A recommendation carousel that assumes infinite scroll may be fine on mobile and broken on a D-pad TV interface. Stating constraints here prevents that class of error.
