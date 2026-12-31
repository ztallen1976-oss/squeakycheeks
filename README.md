# Squeaky Cheeks

Silly math games. Answer integer and fraction problems, build up gas, and clear the room.

| File | What it is |
|---|---|
| `index.html` | Home page: pick a game |
| `classic-cartoon.html` | Classic, cartoon version (seen from above) |
| `first-person-pooter.html` | The same five rooms, seen through your own eyes |
| `classic.html`, `mansion.html` | The retro pixel versions of Classic and First-Person Pooter |
| `toon.js` | Cartoon people, faces, hats, clouds and lettering |
| `toon-rooms.js` | The five rooms and the things a toot can set off |
| `toon-pooter.js`, `toon-gl.js` | First-Person Pooter's walls and floors, and its 3D drawing |
| `toon-food.js` | Notorious foods |
| `toon-sounds.js` | Noises for the foods and the things in the room |
| `squeaky-sound.js`, `squeaky-flight.js` | Toots, voices and flying, shared by all versions |
| `cartoon.css` | The cartoon look around the game |
| `fonts/` | Titan One, Fredoka and Press Start 2P (SIL Open Font License) |

Everything is drawn and played by code. There are no sound files.

## What each toot does

| Toot | Lift |
|---|---|
| The Squeaker | A tiny lift, feet dangling |
| The Lingerer | A slow, lazy hover |
| The Trombone | A hop, then a bigger wobbly float |
| Thunder Rumble | Shakes, climbs and flips once |
| The Foghorn | Zips around the room like a let-go balloon |

## Notorious foods

Right answers in a row bring gassier food. A wrong answer starts the count over, but you keep your gas and beans.

| Right in a row | Food | Extra gas squares | Extra beans |
|---|---|---|---|
| 3 | Broccoli, then raw onion | 1 | 1 |
| 5 | Boiled egg, then stinky cheese | 2 | 2 |
| 7 | Cabbage, then Brussels sprouts | 3 | 3 |
| 10 | Chili, then bean burrito | 5 (a full toot) | 5 |

## Things in the room

A toot can set off one thing nearby (a cuckoo clock, a pinata, a raccoon in the trash). Nothing reacts to tapping, and these earn no beans, so they never pull players away from the math.

## Good to know

- No accounts, no names, and no scores are sent anywhere. Progress is saved in the player's browser.
- These are copies of the games in Mr. Allen's Math Class. A change in one place does not change the other.
- A slow device gets simpler drawing by itself. If a device cannot draw the First-Person Pooter at all, it links to Classic.
- Start in a certain room: `classic-cartoon.html?level=3` (1 to 5).

© 2026 Zach Allen. All rights reserved.
