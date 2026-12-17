# Anime World — 3D Open-World RPG Prototype

This project folder contains the playable 3D anime-inspired RPG prototype. It is isolated from the repository's unrelated projects.

## Run on Android
Open `index.html` in a modern mobile browser with an internet connection. Three.js is loaded from a CDN, so the browser needs internet access. No APK has been built yet.

## Current playable features
- Interactive Adventurer Bag panel showing equipped Rookie Sword, healing tonic count, coins, level, treasure progress and raider progress; press BAG / GEAR or the I key to open it. The bag pauses gameplay while open.
- 3D island environment with ocean, beach edge, grass, palm trees, roads and a small harbor village.
- Original stylized 3D player, villagers and Rogue Raider enemies.
- Third-person follow camera and touch joystick; WASD / arrow-key movement for desktop testing.
- Basic walk-cycle animation for the player's legs, body and arms.
- Wandering villagers and NPC interaction, including Captain Rhea's starter quest and Milo the trader greeting.
- Raiders that pursue the player and cause damage at close range.
- Rogue Raider health bars appear overhead when enemies are nearby and update as they take damage.
- Building collision so the player cannot walk through village houses.
- Healing tonics can be purchased from Milo for 30 coins, stored in the local inventory, and used later to restore up to 45 HP.
- Four hidden treasure chests around the island; opening one grants coins and energy, and opened chests stay collected after reload.
- Dodge cooldown and a brief damage-immunity window so dodging can avoid enemy contact damage.
- Sword equipped in the player's right hand with a visible arm-swing attack animation, plus Wind Slash area skill, dodge, sprint toggle, health and energy.
- Sprint movement is faster but drains energy; energy regenerates while walking or standing.
- Live island minimap centered on the player, showing villagers, active raiders and unopened treasure chests.
- Coins, level progression, quest progress and respawn penalty.
- Local browser save for coins, level, quest progress, defeated raiders, tonic inventory, opened chests and player position.
- Quest states for not started, active and completed, including reward claiming if raiders were defeated before speaking to Captain Rhea.

## Controls
- Move: touch joystick or WASD / arrow keys.
- Sword attack: SWORD ATTACK.
- Talk / use: TALK / USE.
- Dodge: DODGE.
- Special skill: WIND SLASH.
- Sprint: RUN: OFF / RUN: ON (uses energy while moving).
- Healing tonic: USE TONIC (consumes one stored tonic and restores up to 45 HP).
- Inventory: BAG / GEAR button or I key; Escape or CLOSE BAG closes it.
- Minimap: top-down island radar at the lower-right of the screen; player is centered.

## Development status
This is an early single-player browser prototype, not a finished game and not an Android APK. The current character meshes are simple 3D placeholders and do not yet match the user's requested reference body style. The reference image needs to be supplied again before that exact body design can be implemented. Detailed character meshes, polished animations, terrain/building collision, full inventory and shops, boss encounters, boats, multiple islands, multiplayer, server-backed accounts, secure admin tools and platform-compliant purchases are not implemented yet.

## Roadmap
1. Replace placeholder character meshes with the approved reference body style and add complete movement/combat animations.
2. Add map collision, improved enemy navigation, and more detailed island environments.
3. Expand inventory and equipment, add more weapon types, quest chains and boss encounters.
4. Add boats and additional islands.
5. Select a publishing platform before designing compliant premium-class purchases.
6. Add server-authoritative accounts, multiplayer and owner-only admin permissions.
7. Package and test the game for Android.
