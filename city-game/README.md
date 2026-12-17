# Anime World — 3D Open-World RPG Prototype

This project folder contains the playable 3D anime-inspired RPG prototype. It is isolated from the repository's unrelated projects.

## Run on Android
Open `index.html` in a modern mobile browser with an internet connection. Three.js is loaded from a CDN, so the browser needs internet access. No APK has been built yet.

## Current playable features
- One Piece direction reset (Build 1.9): the HUD and project identity now identify the Grand Line adventure, and the first named Devil Fruit move, Gum-Gum Pistol, replaces the generic Wind Slash button. It uses an extended rubber-arm strike with its own hit range and energy cost.
- Mobile landscape support (Build 1.9): a fullscreen control requests browser fullscreen and landscape orientation where supported; portrait phones show a rotate-to-landscape prompt, and the HUD/control layout compacts for landscape screens.
- Crystal Hollow minimap (Build 1.8): entering the cave switches the minimap to a cave layout showing your position, the Guardian, the Ancient Relic and the return portal; it switches back to the island map when you leave.
- Live objective guidance (Build 1.7): a floating golden 3D marker points toward the current goal. It guides players to Captain Rhea, the nearest active Raider, the Iron Warden, and inside Crystal Hollow to the Guardian, Ancient Relic and return portal. The HUD shows the objective name and approximate distance.
- Crystal Hollow dungeon: use the glowing blue portal on the island's eastern side to enter a separate crystal cave arena. Explore its cave floor, rock walls and glowing crystal formations, then use the cave portal to return to Dawnreach.
- Crystal Hollow Guardian encounter: a separate 180-HP dungeon guardian patrols the cave, pursues the player, and attacks with its own cooldown. The shared boss HUD changes to show the Guardian while inside the dungeon. Defeating it grants 300 coins, one tonic and 100 XP; its health and defeat state persist in the local save.
- Ancient Relic side objective: find the relic chest inside Crystal Hollow. Recovering it grants 250 coins, one healing tonic and 75 XP. The relic stays collected after reload, and the saved player location remembers which zone they were exploring.
- Three Raider classes: quick, lighter Scouts; balanced Guards; and slower, tougher Brutes. Each class has its own health pool, movement speed, contact damage, size and overhead health-bar label.
- Interactive Adventurer Bag panel showing equipped weapon, attack power, healing tonic count, coins, level, treasure progress and raider progress; press BAG / GEAR or the I key to open it. The bag pauses gameplay while open.
- Weapon progression: buy the Iron Sword from the inventory for 120 coins, then equip it. It raises normal sword damage from 20 to 30 and improves Wind Slash damage; ownership and equipped weapon are saved locally.
- Armor progression: buy Traveler Armor from the inventory for 100 coins, then equip it for +30 maximum HP and reduced damage from raiders and the Iron Warden. Armor ownership, equipped state and current HP are saved locally.
- Enemy loot drops: defeated Rogue Raiders leave glowing pickups on the ground. Collect gold drops for 15 extra coins or occasional tonic drops for one healing tonic. Uncollected drops, their locations and the loot collection count persist in the local save; drops also appear on the minimap.
- XP and level progression: defeat raiders for 25 XP, open treasure chests for 15 XP, claim Captain Rhea's completed quest for 50 XP and defeat the Iron Warden for 100 XP. Every 100 XP grants a level; current XP and level are saved locally.
- 3D island environment with ocean, beach edge, grass, palm trees, roads and a small harbor village.
- Original stylized 3D player, villagers and Rogue Raider enemies.
- Third-person follow camera and touch joystick; WASD / arrow-key movement for desktop testing.
- Basic walk-cycle animation for the player's legs, body and arms.
- Wandering villagers and NPC interaction, including Captain Rhea's starter quest and Milo the trader greeting.
- Raiders that pursue the player and cause damage at close range.
- First island boss: the Iron Warden appears after the three-raider quest, waits at the northern shore, has a dedicated boss health bar, follows the player during the encounter and uses a cooldown-based close-range strike. Defeating the Warden grants 400 coins and a level-up.
- The minimap marks the unlocked Iron Warden with a purple marker; boss health and encounter progress persist in the local save. The island portal is marked in cyan.
- Rogue Raider health bars appear overhead when enemies are nearby and update as they take damage.
- Building collision so the player cannot walk through village houses.
- Healing tonics can be purchased from Milo for 30 coins, stored in the local inventory, and used later to restore up to 45 HP.
- Four hidden treasure chests around the island; opening one grants coins and energy, and opened chests stay collected after reload.
- Dodge cooldown and a brief damage-immunity window so dodging can avoid enemy contact damage.
- Sword equipped in the player's right hand with a visible arm-swing attack animation, plus Wind Slash area skill, dodge, sprint toggle, health and energy.
- Sprint movement is faster but drains energy; energy regenerates while walking or standing.
- Live island minimap centered on the player, showing villagers, active raiders and unopened treasure chests.
- Coins, level progression, quest progress and respawn penalty.
- Local browser save for coins, level, quest progress, defeated raiders, tonic inventory, opened chests, Iron Warden encounter/defeat state and player position.
- Quest states for not started, active and completed, including reward claiming if raiders were defeated before speaking to Captain Rhea.

## Controls
- Move: touch joystick or WASD / arrow keys.
- Sword attack: SWORD ATTACK.
- Talk / use: TALK / USE (speak to Captain Rhea, interact with the Iron Warden, enter/leave Crystal Hollow and collect the Ancient Relic). The Crystal Guardian becomes active in the cave; use sword attacks or Wind Slash to defeat it.
- Dodge: DODGE.
- Special skill: WIND SLASH.
- Sprint: RUN: OFF / RUN: ON (uses energy while moving).
- Healing tonic: USE TONIC (consumes one stored tonic and restores up to 45 HP).
- Inventory: BAG / GEAR button or I key; Escape or CLOSE BAG closes it. The inventory includes the Iron Sword purchase/equip control and weapon attack stats.
- Minimap: top-down island radar at the lower-right of the screen; player is centered.

## Development status
Build 1.6 adds a live Crystal Hollow Guardian encounter with its own health, pursuit and attack behavior, a dungeon boss HUD, combat rewards and save-persistent defeat state. Build 1.5 adds Crystal Hollow, a separate cave dungeon zone, a return portal and a save-persistent Ancient Relic reward. Build 1.4 adds three distinct Raider enemy classes with different health, speed, damage and size. Build 1.3 adds XP-based level progression. Build 1.2 added collectible, save-persistent enemy loot drops. Build 1.1 added equipable Traveler Armor with a 130 HP maximum and incoming-damage reduction, alongside the existing weapon progression. This remains a browser prototype; no Android APK or online multiplayer is available yet.

This is an early single-player browser prototype, not a finished game and not an Android APK. The current character meshes are simple 3D placeholders and do not yet match the user's requested reference body style. The reference image needs to be supplied again before that exact body design can be implemented. The character meshes remain placeholders and do not yet match the requested reference body style. Terrain and building collision are still basic. Weapon swapping, gear stats, additional bosses, boats, multiple islands, multiplayer, server-backed accounts, secure admin tools and platform-compliant purchases are not implemented yet.

## Roadmap
1. Replace placeholder character meshes with the approved reference body style and add complete movement/combat animations.
2. Add map collision, improved enemy navigation, and more detailed island environments.
3. Add weapon swapping and gear stats, more quest chains, additional bosses, boats and new islands.
4. Add boats and additional islands.
5. Select a publishing platform before designing compliant premium-class purchases.
6. Add server-authoritative accounts, multiplayer and owner-only admin permissions.
7. Package and test the game for Android.
