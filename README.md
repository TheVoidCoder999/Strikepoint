# Strikepoint

**Strikepoint** is a browser-based tactical FPS practice game built with Three.js. Fight humanoid bots across a brick training map, manage ammunition, collect weapons, and practice with selectable grenades.

## Features

- First-person movement, mouse aiming, sprinting, and jumping
- Humanoid bots that pursue and attack the player, with respawning
- Automatic rifles (hold left-click) and semi-automatic weapons (tap left-click)
- Rifle pickups, finite magazines, reloads, recoil, and hit feedback
- Frag grenades, flashbangs, and smoke grenades: select with 1/2/3, then left-click to throw
- Built-in arena cover and an on-screen HUD
- SG 553 and SSG 553 rifle pickups

## Controls

| Action | Control |
|---|---|
| Move | WASD |
| Look | Mouse |
| Fire automatic weapons | Hold left mouse button |
| Fire semi-automatic weapons | Tap left mouse button |
| Throw equipped grenade | Left mouse button |
| Select grenade | 1 Frag / 2 Flash / 3 Smoke |
| Return to rifle | Q or 0 |
| Reload | R |
| Pick up weapon | E near a pickup |
| Sprint | Shift |
| Jump | Space |
| Pause / resume | Escape |

## Run locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/Strikepoint-xperimental.html`. Three.js loads from jsDelivr, so internet access is required.

## License

MIT
