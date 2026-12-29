# Signalgryning

A browser-based 2D arcade game, created with Gemini as a small experiment in AI personalization, user context, and creative autonomy.
Gemini was given the instruction to create a game suited to my preferences, based on our previous chat history context. After this, iterative feedback was given to refine the game systems.

## Play Online

The player defends a network of nodes against incoming anomalies. Survive enemy waves, collect upgrades, and maintain the network's coherence.


🎮 **Play in your browser**
 
[https://olaelias.github.io/signalgryning/](https://olaelias.github.io/signalgryning/)

## Controls

| Key | Action |
|-----|--------|
| W A S D / Arrow Keys | Movement |
| Mouse | Aim |
| Left Mouse Button / Space | Shoot |
| Shift | Phase Pulse: Damages enemies and restores nodes |
| P | Pause / Resume |
| R | Restart |
| Enter / Space | Start Game |

**Symbols:**
- Circles with halos = Upgrades
- Sharp polygons = Enemies

Game progress can be saved through the pause menu.

## Technical Overview

Developed using HTML5, CSS3, and JavaScript without external libraries.

- **Canvas API:** 2D graphics and animations.
- **Web Audio API:** Procedurally generated music and sound effects.
- **requestAnimationFrame:** Game loop and real-time updates.
- **localStorage:** Local storage of game progress.

The game runs directly in a web browser without installation or a server.
