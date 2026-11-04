# Velocity Rush

A 3D arcade racing game that runs in the browser (Three.js, plain ES modules, no build step, no installs).

## Run it

```bash
python3 serve.py
```

Then open http://localhost:8000. A local server is needed because browsers block ES modules loaded from `file://`.
`serve.py` also runs the WebSocket relay used for local-network multiplayer.
Three.js and the fonts load from CDNs, so the first run needs an internet connection.

## Modes

- **Story Mode**: 8 chapters with characters, briefings and goals (1v1 duels, team races, drift, time attack, knockout, grand prix final). Each win unlocks the next chapter.
- **Quick Race**: 1v1, 2v2, 3v3 or a 6-car free-for-all against AI, on 3 tracks, with laps, difficulty and super powers on or off. Knockout mode removes the last car every lap.
- **Local Multiplayer**: 2-player split-screen, as rivals or as co-op teammates against AI.
- **Online Multiplayer**: up to 6 players with room codes. Race, knockout, 1v1/2v2/3v3/FFA, AI fill, super powers.
- **Challenges**: time trials, drift scores, knockout and hard-difficulty races, with saved bests.
- **Open World Tour**: a 2 km × 2 km island with downtown, a coastal highway, ridge roads, lakes and traffic. Collect 45 coins, beat 6 speed traps and win 4 checkpoint sprints. Solo or 2-player.
- **Garage**: 4 cars with different stats, bought with credits.
- **Super Powers**: 6 powers to unlock and equip. AI rivals carry them too.

| Power | Effect |
|---|---|
| ⚡ Overdrive | 3 s of huge thrust and higher top speed |
| 💥 Shockwave | Blasts every car within 24 m off its line |
| 🛡️ Aegis Shield | 5 s immune to hits and EMP; you bulldoze other cars |
| 👻 Phantom Phase | 4 s passing through cars, full grip off-road |
| 🌀 EMP Pulse | Stalls rivals within 110 m for 2.5 s |
| ✦ Blink | Teleports 45 m ahead along the road |

Progress (credits, cars, powers, story, challenge bests, open-world collectibles) is saved in `localStorage`.

## Online multiplayer

Open **Online Multiplayer**, type a name, then:

- **Host Online Room** (internet): you get a 5-letter code. Friends open the game anywhere and join with it. Connections are peer-to-peer over WebRTC (PeerJS). PeerJS's public server only introduces the players; race data goes directly between browsers.
- **Host on Local Network**: uses the relay in `serve.py`. Friends on the same Wi-Fi open `http://<host-computer-IP>:8000` (printed when the server starts) and join with the code. Use this if an internet room won't connect, which can happen on strict school or office networks.

Joining tries the local relay first, then the internet.

How it works:
- Star topology: every client talks to the host, and the host relays to everyone else.
- Each player's browser simulates its own car and sends its state 20 times a second. Remote cars are smoothed and extrapolated between updates.
- The host simulates the AI cars, runs knockout eliminations and decides when the race ends.
- When someone fires a super power, the event is broadcast and each browser applies the effect to the cars it owns.
- If a player disconnects, their car is removed. If the host leaves, everyone returns to the online menu.

For players far apart, peer-to-peer can fail behind some routers. The fix is a TURN server, which PeerJS can be configured with.

## Controls

| Action | P1 / Solo | P2 | Gamepad |
|---|---|---|---|
| Accelerate | W (solo: ↑ too) | ↑ | RT |
| Brake / reverse | S | ↓ | LT |
| Steer | A / D | ← / → | Left stick |
| Handbrake / drift | Space | / or Right Ctrl | A |
| Nitro | Left Shift | Right Shift | X / B |
| Super power | E | Enter | LB |
| Reset to road | R | Backspace | Y |
| Camera (chase / far / hood) | C | . | RB |
| Pause | Esc | | |

Drifting fills the nitro bar and charges your super power twice as fast.

## Code layout

| File | Purpose |
|---|---|
| `src/game.js` | Renderer, bloom post-processing, fixed-step loop (120 Hz physics), split-screen viewports |
| `src/car.js` | Car mesh and arcade physics (grip, drift, nitro, power effects) |
| `src/track.js` | Spline roads: sampling, nearest-point queries, road/kerb/wall meshes |
| `src/ai.js` | AI driver: look-ahead steering and bend-based braking |
| `src/powers.js` | Super power definitions, charging, activation and AI usage |
| `src/fx.js` | Sparks, shockwave rings, shield bubble, light trails |
| `src/session-race.js` | Circuit races: grid, laps, ranking, teams, knockout, goals, results |
| `src/session-world.js` | Open world: terrain, road network, collisions, coins, speed traps, sprints, traffic |
| `src/session-menu.js` | Showroom scene behind the menus |
| `src/env.js` | Sky, clouds, mountains, lights, scenery, grandstands, billboards |
| `src/hud.js` | HUD overlay and minimap |
| `src/ui.js` | Menus, story briefings, garage, powers, pause and results screens |
| `src/data.js` | Cars, tracks, story chapters, challenges |
| `src/net.js` | Online rooms: PeerJS (internet) and WebSocket relay (LAN) transports, host relay |
| `serve.py` | Static file server with no caching, plus the LAN WebSocket relay |

## Ideas for next steps

- Online open-world sessions and a dedicated TURN server for hard NATs
- Imported car models (glTF) and real audio samples
- More tracks and a track editor
- Car upgrades and paint shop
