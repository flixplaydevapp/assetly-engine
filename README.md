# Assetly Engine

**Build your own story-driven Minecraft games — right inside Minecraft, without writing a single line of code.**

Assetly Engine is a complete in-game game-creation toolkit. Create NPCs that talk, walk and react, write branching dialogues and quests, film cutscenes, script game logic with visual nodes, design custom items and recipes, shape the atmosphere of your world — and when your game is ready, **export it as a standalone playable world** that anyone can open from the Singleplayer menu.

Press **F7** in game to open the editor hub.

---

## ✨ What you can create

### 🧍 Characters
- **NPC Creator** — skins (player name, URL or file), equipment, accessories, custom 3D models, name tags and interaction triggers
- **NPC Behavior & Logic** — state machines, patrols, following, reactions, and a node-based logic graph per NPC
- **Model & Animation Editor** — import Blockbench / GeckoLib / OBJ models and create keyframe animations with sound and particle markers

### 📖 Story
- **Dialogue Editor** — branching conversations, conditions, timed answers, locked or hidden choices, voice lines and effects
- **Quest Creator** — objectives (collect, bring, kill, talk, reach, survive…), rewards, and an in-game quest journal (**J**)
- **Story & Decision System** — a visual story-flow canvas (chapters, scenes, dialogues, decisions, conditions, endings), important and hidden choices with real consequences, timed decisions, scoped story variables (player, world, global, NPC, quest, scene) and a saved decision history

### 🎬 Cinematics
- **Cinematic Camera Editor** — keyframed camera paths with a live preview
- **Scene Manager** — timeline scenes that combine camera, NPCs, dialogue, sound, particles and world actions
- **Cinematic Recorder** — record your own or an NPC's movement with one key (**F9**), edit keyframes, preview with a locked camera and replay it on any NPC

### 🧠 Logic
- **Visual Script Editor** — node-based scripting with events, conditions, variables, loops and actions
- **Event Blocks** — interaction blocks that can be stretched over any area (click, step on, approach, redstone…)
- **GUI Creator** — custom menus, shops, storages, crafting windows and lock puzzles

### 🌍 World
- **World Region Editor** — cube, box, sphere, cylinder or custom-shape regions with triggers (enter, leave, stay, NPC enter / leave, condition, variable change, item use), cooldowns, one-shots and priorities
- **Structure Editor** — moving structures such as doors, lifts and bridges (safe with chests and other block entities)
- **Environment Controller** — time, weather, fog, sky and light colours, ambient particles and soundscapes per area, with smooth transitions — compatible with **Iris** shaders

### 🎨 Assets
- **Custom Item Editor** — items without code: look, your own PNG textures or Blockbench models, durability, rarity, glint, weapon stats, special abilities and actions on right click, left click, NPCs and blocks
- **Crafting Editor** — shaped and shapeless recipes, recipes for custom GUIs only, conditional recipes, quest-unlocked recipes and recipes requiring an item
- **Audio Manager** — sound events with WAV / OGG import, spatial sound, range, fades, loops, sound zones and sync with scenes, cutscenes, dialogues and animations
- **Particle Editor** — custom particle effects
- **Asset Library & Project Manager** — search, tags, previews, usage info, import / export, project versions, backups and restore

---

## 🏁 Permanent World Export — ship your game

When your game is finished, the **Finalize & Export Game** wizard turns your project and world into a **finished Minecraft save**:

- custom world name, game title, author, version and **world icon** (from a PNG, your asset library or a screenshot)
- world settings: game mode, difficulty, commands, hardcore — with a preview of the Singleplayer list entry
- a **START GAME** screen with your intro text, and what starts first (scene, story, quest or event)
- checks for missing files and problems before exporting
- a safe export: your project is backed up, every copied file is verified, and your developer world is never changed

The exported world runs in **Playable Mode**: all game data lives inside the save, everything loads automatically, and the editors and developer commands are hidden from players. Just share the world folder.

---

## 🚀 Getting started

1. Install the mod together with **Fabric API**.
2. Open a world and press **F7**.
3. Create a project in the **Project Manager**, then open any editor from the hub.
4. Type **/amp help** in chat for a clickable overview of all commands.

---

## 📋 Requirements

- Minecraft **26.3**
- **Fabric Loader** 0.20.1 or newer
- **Fabric API**
- **Java 25**
- Must be installed on **both client and server** (works in singleplayer)
- Optional: **Sodium**, **Iris**

## ⚠️ Good to know

- Custom files (sounds, textures, models) are fully supported in singleplayer and for LAN hosts. On dedicated servers, every player needs the mod, and custom files are not sent to clients automatically yet.
- Large parts of the code were written with the help of an AI assistant (Claude) and were reviewed and tested by the author.
- The mod opens the system file picker and file explorer, imports files you choose, and can download NPC skins from URLs you enter.

## 🐞 Bugs & suggestions

Found a bug or have an idea? Please use the **Issues** link on this page. Include your mod version, Minecraft version and your `logs/latest.log`.

## 📜 License

All Rights Reserved © 2026 paratko.
You may use the mod for personal play, include it in modpacks (linking to this page, without re-uploading or modifying it), make videos, and **create, share and sell your own games and worlds made with it** — exported worlds belong to their creators. Re-uploading the mod or reusing its code or assets requires written permission.
