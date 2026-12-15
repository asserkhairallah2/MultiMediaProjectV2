# Sunny Orchard Catcher — V2 (`MultiMediaProjectV2` — Unity `2020.3.49f1` LTS)

A simple, clean, self-contained **2D Fruit Catcher** arcade game built and configured specifically for **Unity `2020.3.49f1` LTS** (2D).

## Gameplay Overview
- **Goal**: Move your basket across the orchard to catch falling fruits and reach the max harvest score (`500` points)!
- **Controls**:
  - **Keyboard**: `Left Arrow` / `Right Arrow` keys only to move the basket horizontally
  - **Pause**: `Esc` or the on-screen **Pause** button
- **Audio**: Silent mode (zero game sounds).

## Items
| Item | Type | Effect |
|---|---|---|
| **Apple** | Fruit (Collect) | `+10` Points |
| **Orange** | Fruit (Collect) | `+15` Points |
| **Banana** | Fruit (Collect) | `+20` Points |
| **Golden Star Fruit** | Bonus Fruit (Collect) | `+35` Points |
| **Bomb** | Hazard (Avoid!) | `-1` Life |
| **Rotten Core** | Hazard (Avoid!) | `-1` Life & `-10` Points |

## Project Structure
- `Assets/Scenes/MainGame.unity` — Main playable game scene (Build Index `0`).
- `Assets/Scripts/` — Modular, easy-to-read C# gameplay, UI, and visual feedback scripts (`Unity 2020.3.49f1` compatible):
  - `Palette.cs` — Single source of truth for all game & UI colors.
  - `Ease.cs` — Lightweight coroutine tween helpers.
  - `GameManager.cs` — Single state machine (`Title`, `Playing`, `Paused`, `Won` at `500`, `GameOver`), score ceiling `500`, lives, and events.
  - `BasketController.cs` — Horizontal player controller (`Left Arrow` / `Right Arrow` only) clamped to camera bounds.
  - `FallingItem.cs` — Fruit & hazard falling motion (`Rigidbody2D.velocity`), gentle spin, and trigger handling.
  - `ItemSpawner.cs` — Timed weighted spawner with gentle speed ramp and active item cleanup.
  - `FeedbackManager.cs` — Pooled particle splashes, catch scale pop, floating score popups, and subtle screen kick.
  - `UIManager.cs` — uGUI + TextMeshPro screens (Title, HUD, Pause, Victory/Game Over).
- `Assets/Prefabs/` — Basket, Fruit, and Hazard prefabs.
- `Assets/Sprites/` — Crisp procedurally generated 2D sprites.

## Opening in Unity
1. Open **Unity Hub**.
2. Add this folder and open with **Unity `2020.3.49f1`**.
3. Open `Assets/Scenes/MainGame.unity` and press **Play**!
