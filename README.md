# Strikepoint

**Strikepoint** is a browser-based tactical FPS practice game built with Three.js. Fight humanoid bots across a compact brick training map, manage ammunition, collect weapons and loot, and train for buy-round-style engagements.

## Features

- First-person aiming and pointer-lock movement
- Automatic rifle fire: hold the left mouse button to fire automatic weapons
- Semi-automatic weapons: tap the left mouse button to fire
- Right-click aiming for scoped rifles
- Humanoid enemy bots with movement, shooting, respawning, and hit effects
- Weapon pickups and finite magazines plus reserve ammunition
- Reloading, sprinting, jumping, recoil, and recoil recovery
- Throwing grenades with smoke, flash, frag, and HE-style impacts
- Destructible-style combat effects, loot-style pickups, and tactical cover
- Built-in bot fallback with an optional loaded HumanoidRobot STL model

## Weapons

Strikepoint includes rifles, snipers, and sidearms such as:

- M4A4 and M4A1-S
- AK-47
- SG 553 / SSG 553
- AUG and FAMAS
- Galil AR
- AWP and SSG 08
- MP9 and MAC-10
- Desert Eagle, USP-S, Tec-9, and CZ75-Auto

## Grenades

- **Frag grenade** — timed explosive damage in an area
- **Flashbang** — briefly blinds nearby targets
- **Smoke grenade** — creates a temporary obscuring cloud

Grenades are thrown with **G**, selected with **1 / 2 / 3**, and the active grenade count is shown in the HUD.

## Controls

| Action | Control |
|---|---|
| Move | WASD |
| Look / aim | Mouse |
| Fire | Hold or tap left mouse button |
| Automatic fire | Hold left mouse button with an automatic rifle |
| Scope | Right mouse button |
| Jump | Space |
| Reload | R |
| Pick up weapon | E |
| Sprint | Shift |
| Throw grenade | G |
| Select grenade | 1 / 2 / 3 |
| Pause / resume | Escape |

## Running locally

Because the game uses ES modules and loads Three.js from a CDN, serve it through a local web server rather than opening the HTML file directly:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/Strikepoint.html`.

An internet connection is required for the Three.js CDN and the optional remote humanoid STL model.

## Technical notes

- Three.js 0.160.0
- Pointer Lock Controls
- STLLoader
- Single-page HTML/CSS/JavaScript implementation
- MIT licensed
