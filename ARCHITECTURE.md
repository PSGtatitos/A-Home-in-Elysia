# A Home in Elysia — MVP Development Specification

## 1. Project overview

**Project name:** A Home in Elysia  
**Type:** 2D top-down farming and exploration game  
**Visual style:** Pixel art  
**Primary platform:** iPhone (through Safari / PWA initially)  
**Secondary platform:** Android and desktop browsers  
**Development environment:** Linux (Pop!_OS)  
**Repository:** Private GitHub repository

### Concept

A Home in Elysia is a cozy farming game in which the player controls a character inspired by a real person.

The player starts with a small house and a neglected piece of land. They can explore their property, collect resources, grow crops, harvest produce and gradually improve their farm.

The game should be enjoyable to play in short sessions. It combines active gameplay with gradual in-game progression.

The game should have a small amount of story, but gameplay is the priority.

### Core design principles

- Easy to pick up and play.
- Comfortable touch controls.
- Pixel-art presentation.
- No pressure to play every day.
- No real-world timers required for normal gameplay.
- Player-directed progression; do not require a fixed quest chain.
- Completing items in the player's To-Do list awards XP and contributes to leveling up.
- Local-first saving.
- Designed for mobile screens from the beginning.
- Expandable architecture without premature complexity.

---

## 2. Technology stack

| Component | Technology |
|---|---|
| Application framework | Expo |
| UI framework | React Native |
| Language | TypeScript |
| 2D rendering | React Native Skia |
| Animation | Reanimated where useful |
| Touch input | React Native Gesture Handler |
| State management | Zustand |
| Persistence | Platform-specific local storage adapter |
| Development tooling | Expo CLI |
| Web bundling | Expo Web |
| Native builds | EAS Build |
| OTA updates | EAS Update, when native deployment is available |
| Version control | Git + private GitHub repository |
| Web hosting | Cloudflare Pages |

Use stable, mutually compatible package versions. Do not blindly install the newest versions if they conflict with the selected Expo SDK.

### Architecture

Use React Native for application UI and Skia for the game world.

The game world should be rendered inside a dedicated Skia canvas. Menus, inventory panels, dialogs and other interface elements can use normal React Native components.

Keep gameplay logic independent from the rendering layer wherever practical.

Do not build a traditional website with a game embedded in it. The game itself is the main application.

---

## 3. MVP features

The MVP should contain the following features and nothing substantially more complicated.

### A. Game world

Create one small, contiguous farm property.

It should contain:

- A small farmhouse.
- A grassy outdoor area.
- A small vegetable garden.
- A few trees.
- Decorative flowers.
- A small pond or water feature.

Use a top-down camera inspired by Stardew Valley.

Requirements:

- Tile-based world.
- Consistent tile dimensions.
- Camera follows the player.
- World larger than the visible screen.
- Basic collision with buildings, trees and obstacles.
- Smooth camera movement.
- Pixel-perfect rendering where possible.

Use temporary placeholder assets initially. Do not spend excessive time producing final artwork before gameplay works.

### B. Player character

Implement a controllable character.

Requirements:

- Four-direction movement.
- Idle animation.
- Walking animation.
- Collision detection.
- Camera follows the character.
- Character faces the direction of movement.
- Interaction with nearby objects.

Use a placeholder sprite initially. Keep the character assets replaceable so a custom character can be introduced later.

### C. Mobile controls

Touch controls are a priority.

Implement:

- Virtual directional joystick on the left.
- Contextual interaction button on the right.
- Responsive layout for different screen sizes.
- Controls must not obstruct important game content.
- Prevent accidental browser scrolling or zooming during gameplay where possible.

Also support keyboard controls for desktop testing.

Suggested keyboard controls:
- WASD / arrow keys: movement.
- E / Space: interact.

### D. Farming system

This is the main gameplay loop.

Implement:

1. Select an empty soil tile.
2. Till the soil.
3. Select a seed.
4. Plant the seed.
5. Water the planted crop.
6. Allow it to grow as in-game time advances.
7. Harvest the mature crop.
8. Add harvested produce to inventory.

For the MVP, include three crops:

- Carrot.
- Potato.
- Strawberry.

Each crop should have data defining:

- Name.
- Seed identifier.
- Harvest item.
- Growth duration.
- Growth stages.
- Watering requirements.
- Harvest quantity.

Crop definitions must be data-driven rather than hardcoded into individual game behaviours.

Use simplified watering mechanics initially. A crop should not require constant attention.

### E. In-game time

Implement a Minecraft-inspired time system.

Requirements:

- Time advances while the game is being played.
- Day/night cycle.
- Visual lighting changes.
- Display current in-game time.
- Display the current day.
- Crops grow according to in-game time.
- Game clock pauses when the game is suspended or closed.

Do not make normal gameplay depend on real-world time.

For the MVP, use a configurable time scale so gameplay can be balanced easily.

### F. Inventory

Implement a simple inventory interface.

Requirements:

- Display collected items.
- Display seed quantities.
- Display harvested crops.
- Allow selecting seeds for planting.
- Items represented by icons or placeholder pixel-art sprites.
- Item quantities update correctly.

Do not implement complex equipment, crafting or trading yet.

### G. To-Do list and progression

The game also serves as a lightweight personal productivity tool. The player chooses what to work on through their own To-Do list rather than following a required sequence of quests.

Requirements:

- Let the player create and manage To-Do items.
- Completing a To-Do item awards XP.
- Track player XP and level.
- Keep task completion optional; do not require daily streaks or real-world timers.
- Keep XP rewards and level thresholds data-driven or configurable so they can be balanced later.

Do not make a quest chain necessary for farm progression. The details of task fields, XP amounts, and level rewards remain to be designed.

### H. Saving and loading

The game must save locally.

Persist:

- Player position.
- Current in-game day and time.
- Inventory.
- Crop positions.
- Crop types.
- Crop growth progress.
- Soil states.
- Basic world state.
- To-Do items and their completion state.
- Player XP and level.

Requirements:

- Save automatically after meaningful changes.
- Save when the application moves into the background where possible.
- Load saved progress when reopening.
- Handle missing or corrupted save data gracefully.
- Include a save schema version to support future migrations.

Create a storage abstraction so the game logic does not depend directly on browser localStorage or a particular native storage package.

No backend or user accounts are necessary for the MVP.

---

## 4. Core play loops

The first playable version should support the farming loop and the productivity progression loop. Neither should depend on a fixed quest sequence.

### Farming loop

1. Open the game.
2. Walk around the property.
3. Find the vegetable garden.
4. Prepare soil.
5. Plant carrot seeds.
6. Water the crops.
7. Explore the property while time passes.
8. Return to the garden.
9. Harvest mature crops.
10. See the harvested carrots appear in inventory.
11. Close and reopen the game.
12. Confirm that progress was saved.

This loop must work reliably before additional content is introduced.

### Productivity progression loop

1. Add personal items to the To-Do list.
2. Complete an item when ready.
3. Receive XP and make progress toward the next level.
4. See the updated task list and progression after reopening the game.

---

## 5. Visual direction

The game should have a cozy pixel-art appearance.

Reference direction:
- Stardew Valley-style top-down perspective.
- Minecraft-like in-game time progression.
- Soft, natural colours.
- Distinct grass and soil tiles.
- Simple but readable character animations.
- Clear visual distinction between interactive and decorative objects.

Do not copy copyrighted sprites or assets from existing games.

Use licensed asset packs or original placeholder artwork.

Keep sprite and tileset dimensions consistent. Prefer nearest-neighbour scaling to preserve pixel-art appearance.

All assets should be replaceable without rewriting gameplay logic.

---

## 6. Suggested project structure

a-home-in-elysia/
├── app/
│   ├── index.tsx
│   └── game.tsx
├── src/
│   ├── game/
│   │   ├── engine/
│   │   ├── world/
│   │   ├── player/
│   │   ├── farming/
│   │   ├── time/
│   │   ├── inventory/
│   │   └── entities/
│   ├── components/
│   │   ├── controls/
│   │   ├── hud/
│   │   └── menus/
│   ├── data/
│   │   ├── crops/
│   │   └── items/
│   ├── storage/
│   ├── state/
│   ├── assets/
│   └── types/
├── assets/
│   ├── sprites/
│   ├── tilesets/
│   ├── audio/
│   └── fonts/
├── docs/
├── tests/
├── app.json
├── package.json
├── tsconfig.json
└── README.md

Adjust this structure if Expo Router or another required Expo convention calls for it. Avoid creating unnecessary abstractions.

---

## 7. Development milestones

### Milestone 1 — Technical prototype

- Create Expo project.
- Configure TypeScript.
- Configure React Native Skia.
- Configure Expo Web.
- Render a pixel-art test scene.
- Implement a scrolling camera.
- Implement player movement.
- Add keyboard and touch controls.
- Verify web and Android builds.

**Acceptance criteria:** A character can move around a scrolling world on desktop and Android.

### Milestone 2 — Farming

- Add soil tiles.
- Implement tilling.
- Implement seed selection.
- Implement planting.
- Implement watering.
- Implement crop growth stages.
- Implement harvesting.

**Acceptance criteria:** The player can complete the basic planting-to-harvest loop.

### Milestone 3 — Time and inventory

- Implement day/night cycle.
- Add in-game clock.
- Add inventory interface.
- Connect harvested crops to inventory.
- Implement local persistence.

**Acceptance criteria:** The game maintains correct progress after closing and reopening.

### Milestone 4 — MVP polish

- Improve placeholder artwork.
- Add basic sound effects.
- Improve mobile controls.
- Add title screen and pause menu.
- Add a new-game option.
- Test different screen sizes.
- Fix gameplay and performance issues.

**Acceptance criteria:** A complete, playable small farming game with To-Do based XP progression is available through a web deployment.

---

## 8. Explicitly out of scope

Do not implement these features during the MVP:

- Multiple islands or large open worlds.
- Multiplayer.
- Online accounts.
- Cloud synchronization.
- Complex dialogue systems.
- Large story campaigns.
- Fishing.
- Complex crafting.
- Animal breeding.
- Large creature collection systems.
- Procedural world generation.
- Monetization.
- In-app purchases.
- Push notifications.
- Real-world crop timers.

These can be considered after the MVP is complete.

---

## 9. Engineering requirements

- Use strict TypeScript.
- Avoid `any` unless genuinely necessary and documented.
- Separate game logic from UI and rendering.
- Keep crop and item definitions data-driven.
- Avoid putting all gameplay logic in a single component.
- Keep game state deterministic where practical.
- Use delta time for movement and animation.
- Avoid unnecessary React re-renders in the game loop.
- Handle browser resizing and orientation changes.
- Consider low-memory mobile devices.
- Avoid loading unnecessarily large textures.
- Provide useful error handling.
- Write tests for crop growth, harvesting, time progression and save/load logic.

Do not implement a complicated ECS architecture unless the project genuinely needs one.

---

## 10. First task for Codex

Start by implementing Milestone 1 only.

Before writing substantial code:

1. Inspect the installed Node.js and package manager versions.
2. Choose a compatible Expo SDK.
3. Verify that React Native Skia works with the selected Expo SDK and web target.
4. Initialise the project.
5. Configure TypeScript and the required dependencies.
6. Implement a minimal game canvas.
7. Create a small test map.
8. Add player movement and camera scrolling.
9. Add basic keyboard and touch input.
10. Document how to run the project on Linux, Android and web.

Do not implement the complete farming game yet.

Do not introduce a backend, authentication or cloud database.

Do not claim iOS compatibility has been verified unless it has actually been tested.

At the end, provide:
- Files created.
- Dependencies installed.
- Commands to run the project.
- Known compatibility limitations.
- Tests performed.
- Remaining tasks for Milestone 1.

**The objective is to get a small, working cross-platform prototype running before expanding A Home in Elysia.**
