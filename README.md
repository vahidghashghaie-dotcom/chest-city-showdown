# Chest City Showdown

A 3D cartoon city shooter that runs in your web browser.

Start with a pistol, hunt the glowing chests around the city to unlock stronger guns, and battle the AI crew roaming the streets in waves.

**Gun ladder:** Pistol → Shotgun → Rifle → Minigun → Bazooka → Rocket Launcher (fires 3 homing rockets)

## Play

Open `index.html` in a browser, or use the GitHub Pages link once Pages is turned on.

## Controls

| | Computer | Phone / tablet |
|---|---|---|
| Move | WASD or arrow keys | Left thumb |
| Aim | Mouse | Right thumb |
| Shoot | Click (or Space) | Right thumb, pushed further |
| Switch guns | 1–6, mouse wheel, Q / E, or tap a slot | Tap a gun slot |
| Sound | M | — |

## Saving

Progress (wave, score, guns, ammo, health, position) saves automatically every 10 seconds, at each new wave, and when you leave the page. There's also a **Save game** button. Saves are kept in your browser on that device; getting knocked out clears the save.

## Built with

[three.js](https://threejs.org/) r128, loaded from cdnjs. Everything else is in the single `index.html` file.
