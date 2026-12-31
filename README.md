# SKY RAIDER

Fly a plane over the sea and sink enemy ships. A complete single-file HTML5 canvas game — no build step, no dependencies. Developed by Naveed Farbakhsh.

## Play in your browser

Open `index.html` in any modern browser, or host the folder anywhere static files are served.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Fly |
| Space / Mouse click | Shoot (hold for automatic fire) |
| M | Mute sounds |
| Touch: left thumb | Virtual joystick — fly |
| Touch: right side | Hold to shoot |

## Gameplay

- Enemy ships (patrol, cargo, warship) sail across the field and shoot back at you.
- Sink ships to score points; progress through waves of increasing difficulty.
- Sunk ships sometimes drop pickups: ❤ health or a temporary **triple-shot** power-up.
- 3 hearts (upgradable to 5). Getting hit or rammed costs a heart, with brief invulnerability after each hit.

## Tech

Pure HTML + JavaScript canvas — one `index.html` file (~700 lines), zero assets: graphics are drawn procedurally and all sound effects are synthesized with WebAudio. Works on desktop and mobile browsers.
