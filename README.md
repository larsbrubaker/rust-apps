# Rust Apps

[![Rust Apps](readme_hero.png)](https://larsbrubaker.github.io/rust-apps/)

A curated suite of Rust libraries and applications by Lars Brubaker, bundled together as Git submodules so you can clone, build, and update them in one shot.

The stack works from the bottom up: low-level geometry and physics libraries (clipper2-rust, tess2-rust, manifold-rust, tinybvh-rust, box2d-rust, box3d-rust) feed into the AGG-based rendering core (agg-rust + agg-gui), which in turn powers the end-user apps (atomartist, antidote, solitaire, marbles, instant-astronomer, Thingi10K). Everything is pure Rust, runs natively on Windows / macOS / Linux, and most of the apps also build to WebAssembly so you can try them in a browser without installing anything.

[**Download the Launcher**](https://github.com/larsbrubaker/Launcher/releases/latest) — one program that installs, updates and runs every app here (Windows, macOS, Linux).

[**Live stats dashboard**](https://larsbrubaker.github.io/rust-apps/) — stars, forks, watchers, open issues, and open PRs for every repo in the suite, refreshed daily via GitHub Pages.

## Clone with all submodules

```bash
git clone --recurse-submodules https://github.com/larsbrubaker/rust-apps.git
```

To update all submodules to their latest commits:

```bash
git submodule update --remote --merge
```

---

## Support the Project

This project — and the libraries and apps it bundles — is open-source and free to use, maintained in spare time as a labor of love. Friends James Smith and Dan Ruskin help out from time to time too.

If you find it useful, here are a few ways to help keep development going:

- **Star the repo:** Costs nothing and helps others find the project.
- **Report issues:** [Open an issue](https://github.com/larsbrubaker/rust-apps/issues) for bugs or feature ideas.
- **Contribute:** PRs welcome — open an issue first to discuss larger changes.

---

## Repositories

### [clipper2-rust](https://github.com/larsbrubaker/clipper2-rust)

Complete, pure Rust port of the [Clipper2 C++ library](https://github.com/AngusJohnson/Clipper2) by Angus Johnson — polygon clipping and offsetting with support for union, intersection, difference, and XOR operations.

[![clipper2-rust demo](https://raw.githubusercontent.com/larsbrubaker/clipper2-rust/main/docs/demo-screenshot.png)](https://larsbrubaker.github.io/clipper2-rust/)

[Live Demo](https://larsbrubaker.github.io/clipper2-rust/) · [Repository](https://github.com/larsbrubaker/clipper2-rust)

---

### [Box2D Studio and box2d-rust](https://github.com/larsbrubaker/box2d-rust)

Explore 155 samples in 16 categories with a Rust port of Erin Catto’s [Box2D v3](https://github.com/erincatto/box2d). Box2D Studio uses the same agg-gui application on the desktop and in the browser. Drag bodies, inspect contacts and step through a simulation. See [sample coverage](https://github.com/larsbrubaker/box2d-rust/tree/main/demo/native) for differences from upstream.

Run locally with `cargo run --release --manifest-path box2d-rust/demo/native/Cargo.toml`.

[![box2d-rust demo](https://raw.githubusercontent.com/larsbrubaker/box2d-rust/main/readme_hero.jpg)](https://larsbrubaker.github.io/box2d-rust/)

[Live Demo](https://larsbrubaker.github.io/box2d-rust/) · [Repository](https://github.com/larsbrubaker/box2d-rust) · [crates.io](https://crates.io/crates/box2d-rust)

---

### [box3d-rust](https://github.com/larsbrubaker/box3d-rust)

Pure Rust port (just started) of [Box3D](https://github.com/erincatto/box3d) by Erin Catto — the new 3D physics engine released in June 2026, ported module by module with exact behavioral matching following the same playbook as box2d-rust.

[![box3d-rust demo](https://raw.githubusercontent.com/larsbrubaker/box3d-rust/main/readme_hero.jpg)](https://larsbrubaker.github.io/box3d-rust/)

[Live Demo](https://larsbrubaker.github.io/box3d-rust/) · [Repository](https://github.com/larsbrubaker/box3d-rust) · [crates.io](https://crates.io/crates/box3d-rust)

---

### [tess2-rust](https://github.com/larsbrubaker/tess2-rust)

Pure Rust port of [libtess2](https://github.com/memononen/libtess2) — the SGI tessellation library for converting complex polygons (including self-intersecting and with holes) into triangles.

[![tess2-rust demo](https://raw.githubusercontent.com/larsbrubaker/tess2-rust/main/demo/src/static/tess2.png)](https://larsbrubaker.github.io/tess2-rust/)

[Live Demo](https://larsbrubaker.github.io/tess2-rust/) · [Repository](https://github.com/larsbrubaker/tess2-rust)

---

### [agg-rust](https://github.com/larsbrubaker/agg-rust)

Pure Rust port of [Anti-Grain Geometry (AGG) 2.6](http://www.antigrain.com/) — a high-quality 2D vector graphics rendering engine with sub-pixel accuracy and anti-aliasing.

[![agg-rust demo](https://raw.githubusercontent.com/larsbrubaker/agg-rust/master/docs/screenshot.png)](https://larsbrubaker.github.io/agg-rust/)

[Live Demo](https://larsbrubaker.github.io/agg-rust/) · [Repository](https://github.com/larsbrubaker/agg-rust)

---

### [agg-gui](https://github.com/larsbrubaker/agg-gui)

A Rust GUI framework built on top of [agg-rust](https://github.com/larsbrubaker/agg-rust) — provides widgets, layout, and rendering for desktop applications using AGG as the rendering backend.  Immediate-mode widget tree, Y-up coordinates, halo-AA GL pipeline, multi-touch support.

[![agg-gui demo](https://raw.githubusercontent.com/larsbrubaker/agg-gui/main/agg-gui/readme_hero.png)](https://larsbrubaker.github.io/agg-gui/)

[![crates.io](https://img.shields.io/crates/v/agg-gui.svg)](https://crates.io/crates/agg-gui) · [Live Demo](https://larsbrubaker.github.io/agg-gui/) · [Repository](https://github.com/larsbrubaker/agg-gui)

---

### [manifold-rust](https://github.com/larsbrubaker/manifold-rust)

Pure Rust port of the [Manifold](https://github.com/elalish/manifold) 3D geometry library — fast, robust, watertight boolean operations on triangle meshes.

[![manifold-rust demo](https://raw.githubusercontent.com/larsbrubaker/manifold-rust/main/README_HERO.png)](https://larsbrubaker.github.io/manifold-rust/)

[Live Demo](https://larsbrubaker.github.io/manifold-rust/) · [Repository](https://github.com/larsbrubaker/manifold-rust)

---

### [tinybvh-rust](https://github.com/larsbrubaker/tinybvh-rust)

[![crates.io · unpublished](https://img.shields.io/badge/crates.io-unpublished-lightgrey.svg)](https://github.com/larsbrubaker/tinybvh-rust/blob/main/PORTING_PLAN.md)
[![Install from GitHub](https://img.shields.io/badge/install-GitHub-24292f.svg)](https://github.com/larsbrubaker/tinybvh-rust#quick-start)
[![API guide](https://img.shields.io/badge/docs-API_guide-007ec6.svg)](https://github.com/larsbrubaker/tinybvh-rust#api-guide)

A safe, pure Rust port of [TinyBVH](https://github.com/jbikker/tinybvh) in progress. Pin a ray on a Thingi10K mesh and compare axis-aligned and rotated bounding boxes as you switch builders. The Sponza X-ray shows how many leaves each ray tests. Explore single and double precision, instancing, collisions and WebGPU traversal. Try the progressive path tracer on 1.7 million triangles in Sponza or trace a car made of 44,692 voxels.

[![tinybvh-rust ray explorer](https://raw.githubusercontent.com/larsbrubaker/tinybvh-rust/main/README_HERO.png)](https://larsbrubaker.github.io/tinybvh-rust/)

[Live Demo](https://larsbrubaker.github.io/tinybvh-rust/) · [Repository](https://github.com/larsbrubaker/tinybvh-rust) · [Rust vs. C++ benchmarks](https://github.com/larsbrubaker/tinybvh-rust#native-performance)

---

### [solidmesh](https://github.com/larsbrubaker/solidmesh)

Solid modeling on triangle meshes in pure Rust — booleans (on manifold-rust), fillets and chamfers, repair and SDF operations that keep closed solids closed, on clean parts and messy real-world meshes alike. MatterCAD's geometry kernel, moving into its own library: fillets and chamfers already run from it.

[![solidmesh demo](https://raw.githubusercontent.com/larsbrubaker/solidmesh/main/README_HERO.png)](https://larsbrubaker.github.io/solidmesh/)

[Live Demo](https://larsbrubaker.github.io/solidmesh/) · [Repository](https://github.com/larsbrubaker/solidmesh)

---

### [solidfem](https://github.com/larsbrubaker/solidfem)

Linear-static structural analysis on tetrahedral meshes in pure Rust, for native and WebAssembly: 10-node elements and a solver that runs in slices, checked against textbook answers. The demo covers solid bars and thick-walled tubes; arbitrary and thin-walled parts are not ready yet, and it is not for safety-critical use.

[![solidfem demo](https://raw.githubusercontent.com/larsbrubaker/solidfem/main/README_HERO.jpg)](https://larsbrubaker.github.io/solidfem/)

[Live Demo](https://larsbrubaker.github.io/solidfem/) · [Repository](https://github.com/larsbrubaker/solidfem)

---

### [colmap-rust](https://github.com/larsbrubaker/colmap-rust)

Pure Rust port (just started) of [COLMAP](https://github.com/colmap/colmap) 4.2.0 — Structure-from-Motion and Multi-View Stereo, from photos to camera poses, point clouds and meshes. Built on agg-gui from day one, so the same app runs natively and in the browser on WebGPU; COLMAP's own tests are ported 1:1 as the spec.

[Live Demo](https://larsbrubaker.github.io/colmap-rust/) · [Repository](https://github.com/larsbrubaker/colmap-rust)

---

### [whistle-rust](https://github.com/larsbrubaker/whistle-rust)

Pure Rust port (in progress) of [Whistle](https://huggingface.co/Cactus-Compute/whistle), Cactus Compute's 16.9 MB on-device speech-to-text model — English, German, French, Spanish, Italian, Dutch and Polish, natively and in the browser. Ported stage by stage against upstream's Apache-2.0 JAX reference running on the same weights; the speech input for MatterCAD Rust.

[Repository](https://github.com/larsbrubaker/whistle-rust)

---

### [NativeInstaller](https://github.com/larsbrubaker/NativeInstaller)

A pure-Rust Windows installer engine: one setup exe that installs, upgrades and, as its own uninstaller, removes a product, with a three-page wizard or none at all (`/SILENT`, `/VERYSILENT`). Files are packed into the exe as one LZMA2 stream with SHA-256 checks, so a damaged download changes nothing, and swapped in only once every new file is written and verified, so an install is never left half done. The wizard is drawn with [agg-gui](https://github.com/larsbrubaker/agg-gui), and there is no C or assembly anywhere in its dependencies.

[Repository](https://github.com/larsbrubaker/NativeInstaller)

---

### [Thingi10K](https://github.com/larsbrubaker/Thingi10K)

Searchable 3D model archive browser for the [Thingi10K dataset](https://ten-thousand-models.appspot.com/) — 10,000 Thingiverse models with mesh quality metadata. The same Rust viewer runs on desktop and GitHub Pages.

[![Thingi10K demo](https://raw.githubusercontent.com/larsbrubaker/Thingi10K/main/docs/screenshot.png)](https://larsbrubaker.github.io/Thingi10K/)

[Live Demo](https://larsbrubaker.github.io/Thingi10K/) · [Repository](https://github.com/larsbrubaker/Thingi10K)

---

### [atomartist](https://github.com/larsbrubaker/atomartist)

Visual node-based 3D design tool in pure Rust. Wire together typed nodes — primitives, transforms, boolean operations, extrusions, imported meshes — and watch the resulting 3D geometry update live in the viewport. Built on [agg-gui](https://github.com/larsbrubaker/agg-gui), [manifold-rust](https://github.com/larsbrubaker/manifold-rust), [clipper2-rust](https://github.com/larsbrubaker/clipper2-rust), and [tess2-rust](https://github.com/larsbrubaker/tess2-rust). Runs natively (Windows / macOS / Linux) and in the browser (WASM via WebGPU / WebGL2).

[![atomartist demo](https://raw.githubusercontent.com/larsbrubaker/atomartist/main/readme_hero.png)](https://larsbrubaker.github.io/atomartist/)

[Live Demo](https://larsbrubaker.github.io/atomartist/) · [Repository](https://github.com/larsbrubaker/atomartist)

---

### [antidote](https://github.com/larsbrubaker/antidote)

Bubble-trap virus puzzle game in Rust — rendered with [agg-gui](https://github.com/larsbrubaker/agg-gui), physics by [rapier2d](https://rapier.rs/), persisted to a multi-game Supabase Postgres backend. Runs natively (winit + wgpu) and in the browser (WebAssembly).

[![antidote demo](https://raw.githubusercontent.com/larsbrubaker/antidote/main/readme_hero.png)](https://larsbrubaker.github.io/antidote/)

[Live Demo](https://larsbrubaker.github.io/antidote/) · [Repository](https://github.com/larsbrubaker/antidote)

---

### [solitaire](https://github.com/larsbrubaker/solitaire)

Play Klondike, FreeCell, Spider or Mom’s Solitaire from the home screen. Choose **More Games** for Marlin Eller’s collection of 55 games with 67 rule configurations. Desktop and browser versions share the same Rust rules and [agg-gui](https://github.com/larsbrubaker/agg-gui) interface.

[![solitaire demo](https://raw.githubusercontent.com/larsbrubaker/solitaire/main/readme_hero.png)](https://larsbrubaker.github.io/solitaire/)

[Live Demo](https://larsbrubaker.github.io/solitaire/) · [Repository](https://github.com/larsbrubaker/solitaire)

---

### [AstroRock](https://github.com/larsbrubaker/AstroRock)

A faithful Rust port of AstroRock, the 1995–97 Windows 95 DirectDraw asteroids game by Lars Brubaker — the original 8-bit palettized compositor, deterministic 30 Hz simulation, sprites, sounds, and music, rebuilt on [agg-gui](https://github.com/larsbrubaker/agg-gui). Runs natively (winit + wgpu) and in the browser (WebAssembly), with tilt-steered touch controls on mobile.

[![AstroRock demo](https://raw.githubusercontent.com/larsbrubaker/AstroRock/main/hero_readme.jpg)](https://larsbrubaker.github.io/AstroRock/)

[Live Demo](https://larsbrubaker.github.io/AstroRock/) · [Repository](https://github.com/larsbrubaker/AstroRock)

---

### [Critters](https://github.com/larsbrubaker/Critters)

Critter Stack — a physics stacking game: build the tallest tower of forest critters you can without anyone falling off the stump. A faithful Rust port of the JavaScript original (hand-drawn vector critters with expressions and idle animations, altitude tiers, wind gusts, synthesized sound), rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui) with [box2d-rust](https://github.com/larsbrubaker/box2d-rust) physics. Runs natively (winit + wgpu) and in the browser (WebAssembly).

[![Critters demo](https://raw.githubusercontent.com/larsbrubaker/Critters/main/hero_readme.png)](https://larsbrubaker.github.io/Critters/)

[Live Demo](https://larsbrubaker.github.io/Critters/) · [Repository](https://github.com/larsbrubaker/Critters)

---

### [Marbles](https://github.com/larsbrubaker/marbles)

Roll a glass marble down a toy-box course of maple and brass, inspired by Marble Madness. Six races, forty-eight long levels, Knockout and team games, alone or with friends: tilt, drag a stick or swipe, on a phone, a desktop, or a big screen with phones as the controllers. Physics is [box3d-rust](https://github.com/larsbrubaker/box3d-rust), stepped the same way every time, and an AI client can play it through its own MCP server.

[![Six glass marbles on a wooden course](https://raw.githubusercontent.com/larsbrubaker/marbles/main/readme_hero.jpg)](https://gf.games/play/marbles/)

[Play it](https://gf.games/play/marbles/) · [Download](https://github.com/larsbrubaker/marbles/releases/latest) · [Repository](https://github.com/larsbrubaker/marbles)

---

### [HDTreeMap](https://github.com/larsbrubaker/HDTreeMap)

A fast disk-usage treemap viewer in the spirit of WinDirStat, QDirStat and GrandPerspective. It scans a drive or folder in parallel and shows every file as a cushion-shaded rectangle sized by how much space it takes. The map fills in live while the scan runs, and it is linked to a folder tree and a file-type legend. You can zoom, highlight, reveal, rescan, and safely Move to Trash. Rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui). Runs natively on Windows, macOS and Linux; the browser demo explores a set of simulated drives.

[![HDTreeMap demo](https://raw.githubusercontent.com/larsbrubaker/HDTreeMap/main/readme_hero.png)](https://larsbrubaker.github.io/HDTreeMap/)

[Live Demo](https://larsbrubaker.github.io/HDTreeMap/) · [Repository](https://github.com/larsbrubaker/HDTreeMap)

---

### [TaskManager](https://github.com/larsbrubaker/TaskManager)

Track processes, CPU, memory and device activity on macOS, Windows and Linux. The desktop app samples your machine in the background. Run with `--demo` to explore the charts with simulated activity.

[![TaskManager demo](https://raw.githubusercontent.com/larsbrubaker/TaskManager/main/docs/summary.png)](https://larsbrubaker.github.io/TaskManager/)

[Download](https://github.com/larsbrubaker/TaskManager/releases/latest) · [Live Demo](https://larsbrubaker.github.io/TaskManager/) · [Repository](https://github.com/larsbrubaker/TaskManager)

---

### [7-minute-workout](https://github.com/larsbrubaker/7-minute-workout)

Follow the classic twelve exercises or build a routine of your own. An animated figure demonstrates each move while a coach counts down and calls side changes. Install the desktop app from Rust Apps Launcher to train offline with four recorded coaches. The browser and desktop versions each keep a local history.

[![7-minute-workout](https://raw.githubusercontent.com/larsbrubaker/7-minute-workout/main/readme_hero.png)](https://larsbrubaker.github.io/7-minute-workout/)

[Download](https://github.com/larsbrubaker/7-minute-workout/releases/latest) · [Live App](https://larsbrubaker.github.io/7-minute-workout/) · [Repository](https://github.com/larsbrubaker/7-minute-workout)

---

### [Notewell](https://github.com/larsbrubaker/Notewell)

A tabbed notepad for reading and editing code and Markdown, in the spirit of Notepad++ and the Windows 11 Notepad. It colours 20 languages by file extension, opens Markdown in a rendered view you can type in, as source, or side by side, and keeps a folder sidebar so the rest of the folder is one click away. Files come back byte for byte (encoding, BOM and line endings are kept), and open tabs, unsaved text included, return next time. Rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui). Runs natively on Windows, macOS and Linux; the browser demo opens Notewell's own source code.

[![Notewell demo](https://raw.githubusercontent.com/larsbrubaker/Notewell/main/readme_hero.png)](https://larsbrubaker.github.io/Notewell/)

[Live Demo](https://larsbrubaker.github.io/Notewell/) · [Repository](https://github.com/larsbrubaker/Notewell)

---

### [FunkFoundry](https://github.com/larsbrubaker/FunkFoundry)

A drum machine, synth and song maker for the Akai MPD26 pad controller, also played with the mouse or the computer's keys. The screen shows every pad, knob and fader as you move it. Record loops into clips, edit their notes, string them into a song and export it as WAV or MP3. The kits are synthesized, and any pad can play a sound of your own. Rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui). Runs natively on Windows, macOS and Linux, and in the browser, where Chrome, Edge and Firefox can hear the MPD26 too.

[![FunkFoundry demo](https://raw.githubusercontent.com/larsbrubaker/FunkFoundry/main/readme_hero.png)](https://larsbrubaker.github.io/FunkFoundry/)

[Live Demo](https://larsbrubaker.github.io/FunkFoundry/) · [Download](https://github.com/larsbrubaker/FunkFoundry/releases/latest) · [Repository](https://github.com/larsbrubaker/FunkFoundry)

---

### [Dog Ear](https://github.com/larsbrubaker/Dogear)

A podcast and audiobook player that opens on what you are listening to, with no recommendations or charts. Search podcasts and free LibriVox audiobooks, paste a feed, or add your own files. It keeps your place in everything, a speed for each show and a queue you build yourself, reads *The Count of Monte Cristo* aloud on your own device in a choice of voices, and has a sleep timer and a [car view](https://larsbrubaker.github.io/Dogear/?car) with large controls. This copy keeps your library in your browser; on [Great Friends Games](https://greatfriendsgames.com/dogear) it is saved to your account and follows you between devices. Rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui).

[![Dog Ear](https://raw.githubusercontent.com/larsbrubaker/Dogear/main/readme_hero.png)](https://larsbrubaker.github.io/Dogear/)

[Live App](https://larsbrubaker.github.io/Dogear/) · [Repository](https://github.com/larsbrubaker/Dogear)

---

### [Launcher](https://github.com/larsbrubaker/Launcher)

One window for every app here: it lists the rust-apps applications and libraries, installs a native app from its latest GitHub release, keeps it updated, and runs it. Web-only apps and libraries open their live demos. Rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui). Runs natively on Windows, macOS and Linux.

[Download](https://github.com/larsbrubaker/Launcher/releases/latest) · [Repository](https://github.com/larsbrubaker/Launcher)

---

### [ScreenSnap](https://github.com/larsbrubaker/ScreenSnap)

A Greenshot-style screenshot tool for the Mac. Press your own global hotkey and the screen freezes — open menus, tooltips and the mouse pointer included — then drag a marquee to copy the region to the clipboard and/or save it as a PNG. A pixel magnifier, crosshair guides and size readout make selections exact. Lives in the menu bar, rendered through [agg-gui](https://github.com/larsbrubaker/agg-gui). Windows and Linux are on the way.

[Repository](https://github.com/larsbrubaker/ScreenSnap)

---

### [instant-astronomer](https://github.com/larsbrubaker/instant-astronomer)

Point your phone at the sky and see what you're looking at — stars, planets, the Sun, the Moon, constellations, all driven by your location, the current time, and (on mobile) the device's compass + IMU. Tap any bright object to identify it: "that's Venus, magnitude −4.4." Rendered entirely through [agg-gui](https://github.com/larsbrubaker/agg-gui) — no separate WebGL / wgpu 3-D pipeline. Runs natively (winit + wgpu) and in the browser (WebAssembly).

[![instant-astronomer demo](https://raw.githubusercontent.com/larsbrubaker/instant-astronomer/master/readme_hero.png)](https://larsbrubaker.github.io/instant-astronomer/)

[Live Demo](https://larsbrubaker.github.io/instant-astronomer/) · [Repository](https://github.com/larsbrubaker/instant-astronomer)
