# Awesome Nano Banana 3 × Live2D

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Entries](https://img.shields.io/badge/curated_entries-22-blue.svg)](#contents)

A curated collection of products, websites, games, open-source tools, and creator experiments that use **Google Nano Banana 3** for layer decomposition, transparent assets, rigging, or related interactive experiences.

> **Scope note:** Nano Banana 3 is an image generation and editing model. Live2D is a separate 2D animation technology. Many projects below are **Live2D-style** browser renderers rather than official Live2D/Cubism projects. Entries are labeled accordingly, and no affiliation with Live2D Inc. is implied.

## Contents

- [Live2D studios and tools](#live2d-studios-and-tools)
- [Creator showcases](#creator-showcases)
- [Websites and interactive experiments](#websites-and-interactive-experiments)
- [Games and game-asset experiments](#games-and-game-asset-experiments)
- [Adjacent ecosystem: not Nano Banana 3](#adjacent-ecosystem-not-nano-banana-3)
- [Official resources](#official-resources)
- [How entries are selected](#how-entries-are-selected)
- [Contributing](#contributing)

## Live2D studios and tools

| Project | Type | What it does | Popularity evidence | Links |
|---|---|---|---|---|
| **LivLiv Player** | Open-source WebGL2 character player & universal NB3/PSD runtime | Lightweight zero-dependency WebGL2 2.5D character player (~57 KB gzipped) with lip sync, MediaPipe webcam face tracking, soft-part cheek-pinch physics, and `@livliv-dev/player/import` (v0.7.2) to directly drive layered `.psd` files, `.k2d` bundles, and rigs from LangCore, KomaRig, Fanhhh, LobeHub, Sayaka, Return7, Kumi0708, VITASID57, and Daisy in the browser. | **1,717 stars / 177 forks** on GitHub (as of 2026-12-11); Apache-2.0. Live2D-style (zero Cubism SDK); ships with 23 starter characters and is integrated by AITuberKit (1.1k+ stars) and VTuber Stage. | [GitHub](https://github.com/livliv-dev/player) · [Live demo](https://livliv-dev.github.io/player/) · [PSD/NB3 importer](https://livliv-dev.github.io/player/example/import.html) · [npm](https://www.npmjs.com/package/@livliv-dev/player) |
| **LangCore Live2D Studio** | Open-source Live2D-style studio | Turns one character sheet into a 47-part pixel-aligned RGBA rig with Nano Banana 3, then animates it with a zero-SDK WebGL2 engine, Physics3, and local face tracking. | **753 stars / 78 forks** on GitHub; one of the fastest-growing NB3 Live2D repositories during the launch window. Code: AGPL-3.0; art assets: CC BY-NC-ND 4.0. | [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [Live demo](https://langcore-live2d-studio.togetherconsider.workers.dev) · [Showcase](https://x.com/misakagogogo/status/2130546112713179347) |
| **KomaRig** | Open-source Live2D-style workbench | Uses Nano Banana 3 to split an illustration into aligned RGBA layers, then adds browser-based mesh deformation, spring physics, expressions, gaze tracking, and asset export. Includes a no-key 12-layer preset. | **257 stars / 37 forks** on GitHub; MIT license. The project explicitly describes itself as Live2D-like and not affiliated with Live2D Inc. | [GitHub](https://github.com/haskaomni/koma-rig) · [Live demo](https://koma.vibeshell.ai/) · [Demo video](https://file.vibeshell.ai/f/15/5lL9WRS.mp4) |
| **nano-banana-3-live2d-rig** | Open-source rig viewer and extractor | Zero-dependency WebGL2 Live2D-style viewer with a 25-part RGBA extraction workflow built with Nano Banana 3 and Antigravity. | **47 stars / 8 forks** on GitHub; MIT license. | [GitHub](https://github.com/fanhhh1103/nano-banana-3-live2d-rig) |
| **LobeHub Live2D Studio** | Open-source browser studio | Turns one illustration into an animated Live2D-style model locally in the browser. Includes an optional Nano Banana 3 layer-splitting workflow and agent skill. | **11 stars** on GitHub; MIT license. Notable for a privacy-first local workflow and optional BYOK splitting. | [GitHub](https://github.com/lobehub/lobehub-live2d-studio) · [Live demo](https://live2d.lobehub.com/) |
| **DUDU · Live2D Playground** | Open-source interactive demo | Combines Nano Banana 3 RGBA layer decomposition with zero-dependency WebGL animation and a second 3D crystal-anatomy scene. | **8 stars / 2 forks** on GitHub; MIT license. Includes detailed production notes on avoiding neck separation and hair clipping. | [GitHub](https://github.com/VITASID57/nanobanana3-live2d-playground) · [Live demo](https://vitasid57.github.io/nanobanana3-live2d-playground/) |
| **Nano Live2D Studio** | Open-source studio and desktop pet | Uses Nano Banana 3 for 38-layer decomposition, with a WebGL2 rig, local face tracking, and Windows/macOS transparent desktop-pet support. | **5 stars / 2 forks** on GitHub; MIT license. | [GitHub](https://github.com/Return7-T/nano-live2d-studio) · [Live demo](https://nano-live2d-studio.nano-live2d-studio.workers.dev) |
| **ChatIMG Character Layers** | Commercial hosted workbench | Splits character art into 3–6 aligned transparent PNG layers, supports single-layer redraws, provides a Live2D-style preview, and exports a layered ZIP. | Official release notes confirm a free interactive demo. Pricing listed at 60 credits for 1K decomposition and 100 for 2K. No independent traffic metric found. | [Product](https://chatimg.ai/zh/character-layers) · [Release notes](https://chatimg.ai/zh/updates) |

### Commercial watchlist

- [PixTV AI Live2D](https://www.pixtv.ai/ai-live-2d) — hosted image-to-Live2D-style product with webcam tracking and export. The page mentions AI image models such as Nano Banana, but does **not explicitly name Nano Banana 3**, so it is not counted as a confirmed NB3 case.

## Creator showcases

| Creator | Case | Why it matters | Links |
|---|---|---|---|
| **@AiDeNier** | **158 FPS dynamic Live2D outfit** | Uses Nano Banana 3 to split a character illustration, then Antigravity to write rigging and physics. Widely cited as the breakout creator example of the NB3 Live2D workflow. | [Creator](https://x.com/AiDeNier) · [Coverage](https://news.qq.com/rain/a/20261209A0FY2X00) |
| **@UFO2002616** | **Avatar parts and expression layers** | Demonstrated extracting eyes, mouth, and other avatar parts as separate layers for rapid expression variation. | [Creator](https://x.com/UFO2002616) · [Coverage](https://www.163.com/dy/article/LDMLP5IG0556703U.html) |

## Websites and interactive experiments

| Project | Category | What it does | Popularity evidence | Links |
|---|---|---|---|---|
| **nano-banana-parallax** | Official Gemini DemoLab skill | Builds scroll-driven 4K multi-plane 2.5D storytelling websites from Nano Banana 3 transparent foreground, midground, and background layers. | Creator demo reported **2,700+ likes and 130k views**. Host repository `google-gemini/demolab` has **6,605 stars / 394 forks**. | [Skill repository](https://github.com/google-gemini/demolab) · [Coverage](https://cloud.tencent.com/developer/article/2805949) |
| **playbanana3** | Open-source 3D playground | Converts one image plus Nano Banana 3 depth, normal, segmentation, and layer maps into an orbitable, relightable browser scene with physics objects and GLB export. | **222 stars / 19 forks** on GitHub; creator post reported roughly **500 likes**. MIT license. | [GitHub](https://github.com/xikhar/playbanana3) · [Live demo](https://xikhar.github.io/playbanana3/) |
| **360° panoramic roaming page** | Creator experiment | Uses Nano Banana 3 to create a 360° panorama and a coding agent to build a draggable browser viewer. | Featured in multiple launch-roundup articles; no reliable public traffic metric found. | [Creator](https://x.com/Angaisb_) · [Coverage](https://cloud.tencent.com/developer/article/2805949) |
| **ChatIMG 2D-to-3D Studio** | Commercial hosted workbench | Generates depth and normal maps, then lets users rotate a scene, move lights, adjust shadows and color temperature, and export a relit PNG. | Ships with a free 3D demo; only perception-map generation consumes credits. No independent traffic metric found. | [Product](https://chatimg.ai/zh/character-layers) · [Release notes](https://chatimg.ai/zh/updates) |

## Games and game-asset experiments

| Project | Category | What it does | Popularity evidence | Links |
|---|---|---|---|---|
| **Cyber Steel** | Side-scrolling mecha game | Cover art, mechs, and pixel maps generated with Nano Banana 3; music generated with Lyria; code written with Neon. Built in one night. | Widely covered launch example. No public repository or verifiable player count found. | [Creator](https://x.com/LyalinDotCom) · [Coverage](https://cloud.tencent.com/developer/article/2805949) |
| **Single-image-to-playable RPG** | Playable RPG demo | Splits a hand-drawn scene into trees, houses, bridges, chests, and characters, then adds collision geometry and keyboard-controlled exploration. | Reported **340+ likes and 15k views**. | [Creator](https://x.com/henrik_gombos) · [Coverage](https://cloud.tencent.com/developer/article/2805949) |
| **fofrAI Sprite Sheet App** | Game-asset web app | Uses Neon plus Nano Banana 3 to generate consistent multi-frame transparent sprite sheets from a reference image, preview them, and export PNG plus JSON atlas. | Reported **1,000+ likes within hours**. | [Creator](https://x.com/fofrAI) · [Coverage](https://cloud.tencent.com/developer/article/2805949) |
| **Nano Banana 3 Sprite Sheet Skill** | Open-source game-asset workflow | Agent skill for Phaser 3, Godot 4, Unity, and Canvas pipelines. Handles pivot locking, alpha premultiplication, atlas packing, and combat timing. | MIT-licensed; publisher reports **20/20 checks passed** on Node 22 with Phaser and Godot exports. | [Product](https://gameskill.dev/skills/nano-banana-3-sprite-sheet) |
| **Banana Studio** | Open-source multi-demo studio | Includes a 165 FPS sprite game, layer studio, 4K 2.5D parallax site workflow, and drop-in agent skills. | **2 stars / 1 fork** on GitHub; MIT license. Early-stage but unusually broad in scope. | [GitHub](https://github.com/machina-exm/banana-studio) |
| **KESTREL 8** | Playable retro-computer experience | A tactile 1984-style computer in the browser with 28 Nano Banana 3 visual assets, CRT shaders, a playable game, and a chiptune tracker. | **1 star** on GitHub; live demo available. Early-stage creator project. | [GitHub](https://github.com/artem-kaseka/nbt-retro-computer) · [Live demo](https://artem-kaseka.github.io/nbt-retro-computer/) |
| **Hide and Seek** | Photo-based browser game | A flashlight hide-and-seek game played inside a photo, powered by Nano Banana 3 and Three.js. | New repository with no meaningful popularity signal yet; included as an early playable example. | [GitHub](https://github.com/ishuagrawal/hide-and-seek) · [Live demo](https://play-hide-and-seek.vercel.app/) |

> As of the snapshot date, no major Steam, App Store, or Google Play game was found that publicly claims its entire asset pipeline was built with Nano Banana 3. The game entries above are creator demos, web games, or production workflows.

## Adjacent ecosystem: not Nano Banana 3

These projects are often mentioned alongside the NB3 Live2D wave, but they use earlier models or different layer-splitting tools. They are included to prevent misattribution.

| Project | Actual stack | Why it is relevant |
|---|---|---|
| **DeepSeek Big Fat Fish Live2D** | Kimi K3 artwork + Seethrough layer splitting + Live2D Cubism + AIRI + DeepSeek + TTS | A popular interactive desktop-pet and wallpaper ecosystem that demonstrates demand for low-cost Live2D production. It predates Nano Banana 3. [GitHub plugin](https://github.com/Ewigkeit1203/dsh-whale-pet) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3831174660) |
| **NanoLive2D** | Earlier Nano Banana model, not Nano Banana 3 | Generates clothing textures that fit an existing Live2D rig. Useful reference for the broader Nano Banana + Live2D category. [GitHub](https://github.com/GBSOSS/nano-live2d) |

## Official resources

- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3)
- [Google AI Studio](https://aistudio.google.com/)
- [Google Flow](https://labs.google/flow/)
- [Live2D official site](https://www.live2d.com/)
- [Live2D Cubism](https://www.live2d.com/en/cubism/)

## How entries are selected

Entries are selected from public GitHub repositories, official product pages, creator showcases, and launch-window coverage. Priority is given to:

1. **Direct evidence** that Nano Banana 3 is used in the workflow.
2. **Runnable or viewable output**, such as a live demo, playable build, video, or exported asset workflow.
3. **Measurable attention**, such as GitHub stars/forks or reported social engagement.
4. **Technical depth**, including layer alignment, rigging, physics, face tracking, export formats, or engine integration.

GitHub statistics are a point-in-time snapshot from **December 10, 2026**. Social metrics are reported by the linked coverage and may change. Stars measure attention, not software quality. Commercial traffic is not ranked because reliable public data was unavailable.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

When submitting an entry, include:

- Project name and direct URL
- Category: Live2D tool, website, game, or creator showcase
- A short English description
- Evidence that Nano Banana 3 is used
- Whether it is official Live2D/Cubism-compatible or Live2D-style
- License and pricing, if applicable
- One popularity signal with a source and date

Please do not submit affiliate links, undisclosed promotions, unsafe downloads, or projects that infringe copyright or trademarks.

## License

The curated list and original documentation in this repository are released under [CC0 1.0 Universal](LICENSE). Linked projects retain their own licenses and trademarks.
