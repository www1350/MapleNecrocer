# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build / Develop

- Visual Studio 2022 or newer, .NET 8 SDK
- Open `MapleNecrocer.sln`, build with `Debug|x64` or `Release|x64`
- CLI build: `dotnet build -c Debug -p:Platform=x64`
- The post-build event copies `bass.dll` to the output directory

## Solution structure

| Project | Purpose |
|---|---|
| `MapleNecrocer` | WinForms .NET 8 desktop app — the GM client UI and MonoGame render surface |
| `WzComparerR2.WzLib` | WZ file format library — reads, decrypts, and parses MapleStory's proprietary `.wz` archives |
| `WzComparerR2.Common` | Shared layer — animation engine (frame/Spine), Direct2D rendering, CharaSim data model (gear, items, skills, etc.), GIF/APNG encoders, config system |
| `WzComparerR2.PluginBase` | Plugin interfaces (`PluginManager`, `PluginEntry`, events) |

All external DLLs live in `../Reference/` (MonoGame, SharpDX, Spine, ManagedBass, DevComponents, AForge).

## Architecture

**Two-window model:** `MainForm` is the control panel (WinForms) — tree views, search boxes, action buttons. `RenderForm` hosts `RenderFormDraw`, a `MonoGameControl` that is the actual map/character viewport rendered with DirectX via SharpDX/MonoGame.

**App startup** (`Program.cs` → `MainForm`):
- MainForm initializes the WZ plugin system, loads WZ archives, and wires up tooltip rendering
- Opens the `RenderForm` as a child window inside MainForm
- RenderForm creates `RenderFormDraw` (the MonoGame draw surface)

**Map rendering** (`Client/MapleMap.cs`):
- `Map` static class holds the current map state (ID, bounds, layers, linked WZ node)
- `Client/` folder: per-entity rendering classes — `MapleCharacter`, `Mob`, `Npc`, `MapObj`, `MapBack`, `MapTile`, `Familiar`, `Pet`, etc. — each reads WZ node data and handles its own draw/update through the MonoGame pipeline

**SpriteEngine** (`Client/SpriteEngine/`): thin 2D rendering helpers over MonoGame — sprite batching, font loading, NURBS curves, keyboard input, text layout. Used by all Client/ entities. This is declared with `global using MonoGame.SpriteEngine` in `Program.cs`.

**Particle system** (`Client/Particle/`): `ParticleSystem`, `ParticleEmitter`, `SceneNode` tree — handles map skeleton animations and particle effects loaded from WZ data.

**Custom UI framework** (`Client/UI/Framework/`): lightweight retained-mode UI (Form, Button, Label, TextArea, ControlManager) rendered inside the MonoGame viewport for in-map overlays like the minimap.

**CharaSim** (`CharaSim/`, `CharaSimControl/`): character/item simulator — displays gear tooltips, stat summaries, set-item effects, skill tooltips. Renders these as overlay forms (not inside the MonoGame surface).

**WZ library** (`WzComparerR2.WzLib`):
- `Wz_File` / `Wz_Image` / `Wz_Node` — the core WZ data model (tree structure loaded from `.wz` files)
- `Cryptography/` — ChaCha20 and Snow2 decrypt transforms for encrypted WZ variants
- `Compatibility/` — version detection, offset calculation, string pool reading for different WZ encodings
- The library auto-detects WZ region/version at load time

**Spine animation** (`WzComparerR2.Common/Animation/`): `SpineAnimator` (v2, v4) loads skeleton data from WZ nodes and drives Spine runtime playback through `spine-monogame`. `FrameAnimator` / `MultiFrameAnimator` handle legacy frame-based WZ animations.

**Audio** (`Client/Sound.cs`): wraps ManagedBass/BASS library for playing `.wav`/`.mp3` from WZ sound nodes.

## Key patterns

- Many Client classes are **static** singletons holding render state for the currently displayed entity (e.g., `Map`, `Game.Player`, `Mob`)
- WZ data is loaded lazily — methods accept a `Wz_Node` and traverse its children on demand
- The MonoGame update/draw loop lives in `RenderFormDraw`, which dispatches to entity classes and the particle system
- DPI awareness is set to `PerMonitor` in `Program.cs`
