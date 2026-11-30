# A Home in Elysia

A Home in Elysia is a small, cozy 2D farming and exploration game being made as a personal project. The player explores a neglected farm, grows crops, and gradually makes the place feel like home.

The game is designed for short, relaxed play sessions, with touch controls and local saves as priorities. It is intended for one player and does not require accounts, a backend, or online features. Players choose their own To-Do items; completing them awards XP and helps them level up, without requiring a fixed quest chain.

## Project status

This repository currently contains the project specification. The playable prototype has not been implemented yet.

The first development milestone is a technical prototype with a scrolling farm scene, a moving player character, and keyboard and touch controls. Farming, in-game time, inventory, and saving come after that foundation works.

## Planned technology

- Expo and React Native with TypeScript
- React Native Skia for rendering the 2D game world
- React Native Gesture Handler for touch input
- Zustand for game state
- Local device/browser storage for saves
- Cloudflare Pages for the web version

These are planned choices; compatibility and package versions will be confirmed during the prototype milestone.

## Development plan

The target is to finish the MVP by **April 2027**.

1. **Technical prototype:** Set up the project, draw a test map, and implement player movement, camera scrolling, and basic controls.
2. **Farming:** Add soil preparation, planting, watering, crop growth, and harvesting.
3. **Time, inventory, and saves:** Add the day/night cycle, inventory, and local save/load.
4. **Polish:** Improve the visuals and controls, add a title and pause screen, and prepare the web deployment.

The MVP is a single small farm, one complete planting-to-harvest loop, and a simple To-Do list that awards XP for completed items. Larger worlds, multiplayer, accounts, cloud saves, crafting, and other expanded features are out of scope for the MVP.

## Getting started

The Expo application has not been initialized yet, so there are no run or install commands at this stage. Setup instructions will be added once the technical prototype and its dependencies are in place.

## Project specification

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full MVP requirements, proposed structure, milestones, and engineering notes.
