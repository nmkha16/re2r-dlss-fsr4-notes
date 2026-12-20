---
layout: default
title: Patch notes
---

# Patch notes

RE2R DLSS + FSR 4 is an REFramework plugin for **Resident Evil 2 (2019)** on Steam. It adds NVIDIA DLSS / DLAA and
AMD FSR 4 upscaling, frame generation (DLSS-G, AMD FSR, ANR FG), DLSS 5 and NVIDIA Reflex / AMD Anti-Lag 2, on both
Steam versions of the game (with and without ray tracing).

**Download:** [RE2R DLSS + FSR 4 on Nexus Mods](https://www.nexusmods.com/residentevil22019/mods/3224)

Newest version first. Versions: [v0.1.4](#v014) · [v0.1.3](#v013) · [v0.1.2](#v012) · [v0.1.1](#v011) ·
[v0.1.0](#v010)

## v0.1.4

*2026-12-20*

Update for **RE2R DLSS + FSR 4**: fixes for FPS drops (log flush spam and fast-turn camera cuts), DLSS 5 without "Post effects at full resolution", and 100% DLAA stability.

### Performance & Frame Generation
- **Eliminated per-frame SceneInfo log spam (RT build):** With Ray Tracing enabled, both the compute and draw velocity passes ran every frame and flipped `last_pass`, triggering ~180–240 synchronous disk-flushed `logf()` writes per second on the recording thread (even with Debug logging off). Each pass kind now logs once on first sight and every 600 reads thereafter.
- **Fixed FPS drops on fast camera movement (RT & Non-RT):** Replaced the raw `View × Projection` matrix delta check in `r2e_vp_cut` (which false-triggered camera cuts on fast mouse flicks / quick-turns `> ~22°/frame`, resetting Frame Generation and dropping generated frames) with FOV-independent angle (`> 90°`), FOV-snap (`> 50%`), and position-teleport (`> 1 m`) checks.

### DLSS 5 & 100% DLAA
- **DLSS 5 ("After post-processing") without "Post effects at full resolution":** Added `UNORDERED_ACCESS` hand-off detection in `hudless_handoff.h` so DLSS 5 ("After post-processing") and HUD-less Frame Generation now detect the TAA-route upscale output below 100%.
- **DLSS 5 ("Before post-processing") on the TAA route:** Routed DLSS through `sa_sharp_target` (`RGBA16F`) when DLSS 5 runs before post-processing at 100% DLAA or below 100% with Sharpening off, ensuring safe typed UAV loads.
- **Stable 100% DLAA (RT build):** Automatically routes 100% (DLAA) through the TAA route in `re2dlss_ui.lua` (where post effects already run at full display resolution) and adds `color == out` `UAV <-> SR` safety barriers in `r2e_run`.

### Known issues
- **Ray Reconstruction / Ray Regeneration** still requires **Post effects at full resolution** on (DLSS-D needs linear HDR scene color before post-processing).
- **DirectX 12 only.** DirectX 11 is not supported.
- **Problems?** Send `reframework\data\re2r-dlss-fsr4\re2r-dlss-fsr4.log` (its first line should read `re2r-dlss-fsr4 v0.1.4 loaded ...`).

DLSS, DLSS Frame Generation, Ray Reconstruction, DLSS 5 and Reflex are NVIDIA's technology; FSR, Anti-Lag 2 and FidelityFX are AMD's. ANR FG is by Apex Compute, included with their permission.

## v0.1.3

*2026-12-05*

Update for **RE2R DLSS + FSR 4**: simpler sharpening on the version with ray tracing, and a fix for movies shown on in-game screens.

### Sharpening (version with ray tracing)
- **One switch, one slider.** Fixes > **Sharpening** (it was "Keep game sharpening") turns sharpening on or off, and Main > **Sharpness** sets how strong it is. Your setting carries over.
- **The game's own sharpening is used by default.** The one case the game doesn't sharpen is below 100% with "Post effects at full resolution" off. There the mod's sharpening fills in automatically, at the same Sharpness. The two never run together.
- **Same sharpness with "Post effects at full resolution" on or off.** At 100% (DLAA) the picture was blurry with it on and oversharpened with it off, because the slider didn't control the game's sharpening there. It does now.
- **Sharpening off means no sharpening at all**, at every resolution. Sharpness 0 is the lightest sharpening, not off.
- **Inventory backdrop:** with "Post effects at full resolution" on and Sharpening off, the inventory's background no longer shows a too-bright picture.

### Movies on in-game screens
- **No more ghosts or smearing in movies shown on screens in the game**, such as the CCTV on the police station's laptop. Fixes > **Clean movies on screens** (on by default).

### Known issues
- **Version with ray tracing:** with "Post effects at full resolution" on and Sharpening off, the picture can still flicker for a frame when the inventory closes.
- **Version without ray tracing:** with DLSS 5 on, the picture can still change for about one frame when the inventory closes. Its sharpening options are unchanged in this update.
- **Clean movies on screens** was tested on the version with ray tracing, with DLSS below 100%. The monitor's scanlines can show some moiré.
- **DirectX 12 only.** DirectX 11 is not supported.
- **Problems?** Send `reframework\data\re2r-dlss-fsr4\re2r-dlss-fsr4.log` (its first line should read `re2r-dlss-fsr4 v0.1.3 loaded ...`).

DLSS, DLSS Frame Generation, Ray Reconstruction, DLSS 5 and Reflex are NVIDIA's technology; FSR, Anti-Lag 2 and FidelityFX are AMD's. ANR FG is by Apex Compute, included with their permission.

## v0.1.2

*2026-11-27*

Update for **RE2R DLSS + FSR 4**, for both Steam versions of Resident Evil 2 (with and without ray tracing): ReShade and RenoDX compatibility, DLSS 5 fixes and stability fixes.

### ReShade and RenoDX
- **Works with ReShade (and RenoDX) in as many setups as possible, in SDR and HDR.**

### DLSS 5
- **One point before the UI for DLSS 5 "after post-processing" and frame generation's HUD-less image**, on both game versions. The HUD stays sharp and untouched, also with 10-bit and HDR output.
- **Inventory: no more flicker when it opens and closes** on the version with ray tracing (confirmed), and the inventory's 3D backdrop gets DLSS 5 too.
- **Ray tracing version, engine mode off (TAA route), below 100%:** DLSS 5 "after post-processing" no longer needs "Post effects at full resolution".

### Fixes
- **Turning DLSS Frame Generation off no longer crashes the game.** A driver reset (TDR) or GPU crash could follow 0.3 to 9 seconds after switching it off.
- **DLSS could switch itself off for the whole session** when two threads started it at the same moment.
- **Universal frame pacing (ANR FG):** steadier pacing, from a fix to how it waits for the game's frames.
- **Settings** are written to a temporary file first, so a crash while saving can't leave a broken file.
- **Game folders with non-English characters** in the path now work.

### Known issues
- **DirectX 12 only.** DirectX 11 is not supported.
- **Version without ray tracing:** with DLSS 5 on, the picture can still change for about one frame when the inventory closes.
- **HDR output** through DLSS 5 "after post-processing" hasn't been tested on an HDR screen yet.
- **Problems?** Send `reframework\data\re2r-dlss-fsr4\re2r-dlss-fsr4.log` (its first line should read `re2r-dlss-fsr4 v0.1.2 loaded ...`).

DLSS, DLSS Frame Generation, Ray Reconstruction, DLSS 5 and Reflex are NVIDIA's technology; FSR, Anti-Lag 2 and FidelityFX are AMD's. ANR FG is by Apex Compute, included with their permission.

## v0.1.1

*2026-11-24*

Bug-fix update for **RE2R DLSS + FSR 4**, for both Steam versions of Resident Evil 2 (with and without ray tracing).

### Fixes
- **Frame generation: no more fps drop when turning the camera fast.** Fast camera turns were mistaken for camera cuts, so frame generation restarted on most frames while you looked around and dropped its generated frames. The shown fps fell toward the base fps. Now only real cuts (rotation of about 45 degrees or more in one frame, or the camera jumping more than 1 m) reset it. Applies to DLSS-G, AMD FSR frame generation and the ray tracing denoisers' history, on both game versions.
- **Less CPU time on the current version (ray tracing), engine mode:** the mod's checks on the engine's memory took about 1.2 ms of CPU per frame; they now take a small fraction of that. Helps fps and 1% lows when the game is CPU-limited.

### Install / update
- **Already on v0.1.0:** take `re2r-dlss-fsr4-v0.1.1-update.zip` and copy its `reframework` folder over the game folder, or reinstall the **Fluffy** package (`re2r-dlss-fsr4-v0.1.1-fluffy.zip`).
- **New install:** install REFramework first (not included: RE2.zip from the [REFramework nightly](https://github.com/praydog/REFramework-nightly/releases) releases for the current version, RE2_TDB66.zip nightly 01366 for the version without ray tracing). Then use the Fluffy package or the all-in-one `re2r-dlss-fsr4-v0.1.1-full.zip` (extract, double-click **Install.bat**). The full steps and features are in the [v0.1.0 notes](#v010).
- In the game: Anti-Aliasing **TAA**, Rendering Mode **Normal**, DirectX 12. Panel: **Insert** > Script Generated UI > **RE2 DLSS/FSR4**.

### Known issues
Same as v0.1.0: DirectX 12 only; ReShade must be `d3d12.dll`, not `dxgi.dll`; with RTSS, see the v0.1.0 notes. **Problems?** Send `reframework\data\re2r-dlss-fsr4\re2r-dlss-fsr4.log` (its first line should read `re2r-dlss-fsr4 v0.1.1 loaded ...`).

DLSS, DLSS Frame Generation, Ray Reconstruction, DLSS 5 and Reflex are NVIDIA's technology; FSR, Anti-Lag 2 and FidelityFX are AMD's. ANR FG is by Apex Compute, included with their permission.

## v0.1.0

*2026-11-23*

First release of **RE2R DLSS + FSR 4**: NVIDIA DLSS / DLAA and AMD FSR 4 upscaling, frame generation, DLSS 5 and low-latency modes for **Resident Evil 2 (2019)** on Steam. It works on both Steam versions of the game. One mod covers both: it detects which version you have and turns on what that version supports.

### ReShade compatibility update

- Fixed a startup crash with ReShade, frame generation and debug logging enabled: GPU timing probes now use native D3D12 command lists while normal rendering keeps ReShade's wrappers.
- Fixed the frame-generation caller check to recognise `re2.exe` and respected a local `d3d12.dll` proxy during early loading.
- Removed the unreliable Steam-copy classification from the log.
- Use ReShade as `d3d12.dll` next to `re2.exe`. Tested with ReShade 6.8, DLSS-G 2x, and DLSS / TAA / FSR upscaling; frame generation and debug logging can stay enabled.

### Install
1. **Install REFramework first.** It is not included in any package.
   - **Current version (ray tracing):** RE2.zip from [REFramework nightly](https://github.com/praydog/REFramework-nightly/releases) (latest).
   - **Older version without ray tracing** (Steam beta `dx11_non-rt`): **RE2_TDB66.zip** from the same page, **nightly 01366** (the last one with that package). The current REFramework loads there but its menu never opens.
2. Pick one package:
   - **Fluffy Mod Manager** (`re2r-dlss-fsr4-v0.1.0-fluffy.zip`): install **RE2R DLSS + FSR4 (Main)**, then press **+** on it and turn on the add-ons for your card:
     - **NVIDIA RTX:** NVIDIA DLSS files. AMD FSR files is optional.
     - **AMD Radeon / Intel Arc:** AMD FSR files.
     - **RTX 20 / 30 / 40:** also MFG Unlocker, for DLSS frame generation (RTX 40: 3x / 4x).
     - **Optional:** ANR FG, and the REFramework D2D crash fix (only if you use D2D mods).
   - **All-in-one** (`re2r-dlss-fsr4-v0.1.0-full.zip`): extract it, then double-click **Install.bat**. It finds the game, checks that REFramework is there (it never replaces your `dinput8.dll`), installs the rest, and moves conflicting mods (OptiScaler, PureDark's UpscalerBasePlugin) to `_dlss_fix_backup`.
   - **Update** (`re2r-dlss-fsr4-v0.1.0-update.zip`): only the plugin and panel, to copy over an existing install.
3. **In the game:** Options > Graphics, set **Anti-Aliasing TAA** and **Rendering Mode Normal**. On the version without ray tracing, also set **Graphics API DirectX 12**, and say **Yes** when the game offers to restart. DirectX 11 is not supported.
4. **The panel:** press **Insert** > Script Generated UI > **RE2 DLSS/FSR4**.

### Features

### Upscaling
- **DLSS / DLAA (NVIDIA RTX) and AMD FSR 4 / FSR 3.1 (any card).** The game's UI stays sharp and out of the upscaler. **F9** switches to the game's TAA to compare.
- **Current version: Post effects at full resolution.** DLSS runs in the game's own (unused) DLSS step, so bloom, tone mapping and the other post effects run at output resolution.
- **Version without ray tracing:** DLSS and FSR replace the game's TAA and upscale. **Post effects at full resolution (experimental)** reconstructs the scene first, so post effects run at output resolution there too.
- **Sharper textures:** textures as detailed as at full resolution when rendering below 100%. Applies live.
- **Sharpness** slider (RCAS after upscaling), and **Keep game sharpening** (Fixes) for the game's own sharpening.

### Frame generation
- **DLSS-G** (RTX 40 / 50; RTX 20 / 30 with MFG Unlocker), up to 6x.
- **AMD FSR** frame generation, 2x, on any card.
- **Universal** pacing with **ANR FG** (Apex Compute's neural frame generation, experimental), up to 6x.
- The HUD is kept out of generated frames.

### Low latency
- **NVIDIA Reflex** and **AMD Anti-Lag 2** work **with or without frame generation**.
- Reflex has On and On + Boost, and waits on the game's main thread, right before the game reads input.

### DLSS 5 (NVIDIA)
- NVIDIA's neural rendering filter on the finished image, with style, presets and per-area strengths. **F11** turns it on and off.

### Ray tracing denoisers (current version, game's Ray Tracing on)
- **DLSS Ray Reconstruction** (NVIDIA RTX) and **AMD FSR Ray Regeneration** (Radeon RX 9000, Windows 11) on the ray-traced reflections.
- **Full-resolution ray-traced reflections.**

### Fixes page
- **High Quality SSR:** less blocky screen-space reflections on floors and wet surfaces, at little GPU cost. Needs Screen Space Reflections on in the game.
- **Replace SSR with FidelityFX SSSR** (current version only): the game's own AMD FidelityFX stochastic reflections, at full internal resolution.
- **Hardware Cursor:** Windows draws the mouse cursor in menus, smooth even with frame generation.
- **Keep game sharpening.**

### What each version gets

| | Current version (ray tracing) | Version without ray tracing (`dx11_non-rt`) |
|---|---|---|
| DLSS / DLAA / FSR 4 | yes, incl. Post effects at full resolution | yes (Post effects at full resolution: experimental) |
| Frame generation (DLSS-G, AMD FSR, Universal / ANR FG) | yes | yes |
| Reflex / Anti-Lag 2, Sharper textures, DLSS 5 | yes | yes |
| High Quality SSR | yes | yes |
| Ray Reconstruction / Ray Regeneration, FidelityFX SSSR | yes | no (that version has no ray tracing or SSSR) |

### Known issues
- **DirectX 12 only.** In DirectX 11 the mod does nothing: check Options > Graphics if the panel shows no upscaler.
- **Older version without ray tracing:** it needs REFramework's **RE2_TDB66** build. It has no engine DLSS step, ray tracing or SSSR, so those options are hidden.
- **Experimental:** Universal pacing / ANR FG, and Post effects at full resolution on the version without ray tracing.
- **ReShade: install it as `d3d12.dll`, not `dxgi.dll`.** As `dxgi.dll`, ReShade wraps the swapchain DLSS frame generation creates. DLSS-G then wrongly sees the game window as not focused and keeps switching frame generation off. Put ReShade's DLL next to `re2.exe` as `d3d12.dll` and leave no `dxgi.dll` there. ReShade still reads its settings from `ReShade.ini`.
- **RTSS / MSI Afterburner:** frame generation runs next to RTSS by default (`AllowUnknownSwapchainHooks=1`). If it still doesn't start and the log names `RTSSHooks64.dll`, exit RTSS, or set its *Application detection level* to *None* for `re2.exe`. Don't stack an RTSS or driver frame cap on top of Anti-Lag 2's frame cap or DLSS-G's dynamic mode.
- **ReShade and RTSS** compatibility comes from RE4R and isn't fully tested on RE2R yet.
- **Problems?** Send `reframework\data\re2r-dlss-fsr4\re2r-dlss-fsr4.log`. Its first line names the version (`re2r-dlss-fsr4 v0.1.0 loaded ...`), and crashes are written there even with debug logging off.

DLSS, DLSS Frame Generation, Ray Reconstruction, DLSS 5 and Reflex are NVIDIA's technology; FSR, Anti-Lag 2 and FidelityFX are AMD's. ANR FG is by Apex Compute, included with their permission.
