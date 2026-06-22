# motion-graphics-director

A collection of tool definitions for cinematic motion graphics production — from concept to storyboard to character animation.

---

## Tools

### `motion_graphics_director`

Transforms any idea into a full cinematic motion graphics production plan with scenes, camera work, VFX, timing, and animation direction.

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| `concept` | string | yes      | Main idea or story input |
| `duration` | number | yes     | Total video duration in seconds |
| `style`   | string | no       | Visual style (e.g. Pixar 3D, anime cinematic, hyper-real motion graphics) |

#### Style Examples

- `Pixar 3D` — warm, expressive characters with cinematic lighting
- `anime cinematic` — high-contrast cel shading with dynamic camera cuts
- `hyper-real motion graphics` — data-driven visuals with fluid transitions
- `noir film` — high contrast black-and-white with dramatic shadows
- `lo-fi 2D` — flat illustration style with subtle grain and muted palette

---

### `character_motion_system`

Ensures consistent motion style, personality, abilities, and visual identity for characters across all scenes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `characters` | array | yes | List of character objects |

Each character object supports:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Character name |
| `color_identity` | string | Defining color palette |
| `abilities` | string | Special powers or skills |
| `motion_style` | string | How the character moves |
| `camera_style` | string | Camera behavior when following this character |

---

### `storyboard_generator`

Converts a story into professional cinematic storyboard panels with camera angles, actions, VFX, and transitions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `story` | string | yes | The story or narrative to storyboard |
| `scene_count` | number | yes | Number of storyboard panels to generate |
