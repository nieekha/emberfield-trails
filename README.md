# Emberfield Trails

A top-down monster-battle RPG on HTML canvas. Walk around a pixel-art town, step into tall grass to trigger a battle, and fight with turn-based attacks.

**Play it:** https://nieekha.github.io/emberfield-trails/

## Controls

- `W` `A` `S` `D` to walk
- `Space` to talk to villagers
- Click an attack button during battles

## How it works

- Collision and battle-zone maps exported from a Tiled tile map and turned into boundary objects
- Movement scrolls the map and foreground layers around the player, with sprite-sheet walking animation
- A random encounter in a battle zone starts a GSAP screen transition into the battle scene
- Turn-based battle system with attack animations (tackle, fireball), health bars and a dialogue box
- Background music and sound effects with Howler.js

## Credit

Built following [Chris Courses'](https://www.youtube.com/@ChrisCourses) JavaScript RPG tutorial. Map and sprite art are from the assets used in that tutorial.
