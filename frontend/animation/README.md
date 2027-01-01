**EN** | [RU](README.ru.md)

# UI, Animation & Motion Graphics

A curated collection of 14 repositories that help developers and AI coding agents create polished, meaningful motion, interactive graphics and videos.

[← Back to Helpers](../../README.md)

## Quick selection

| Goal | Tools |
| --- | --- |
| AI-agent interface | AffectUI |
| UI transitions and microinteractions | Motion, Anime.js |
| Play exported animations | Lottie Web |
| Programmatic videos | Remotion Skills, Motion Canvas |
| Python educational animations | Manim |
| Interactive 2D graphics and editors | Two.js, Konva |
| Custom numeric tweening | TweenJS, Shifty, Ola |
| Interactive 3D scenes | LUME |
| GIF encoding | gifenc |

## Repositories

The order follows the shared screenshots. Each entry contains an upstream demonstration or documentation link plus an original practical application idea.

### 1. AffectUI

**Repository** [flohoeller/affectui](https://github.com/flohoeller/affectui)  
**Stack:** React · UI components

**Purpose:** Ready-made React components for application interfaces and AI-agent workflows: tool execution, approvals, traces, buttons and cards. It is a component collection, not a general-purpose animation engine.

**Upstream example** [Reaction Bar](https://www.affectui.com/components/reaction-bar) — interactive reaction controls; [component catalog](https://github.com/flohoeller/affectui#components).  

**Practical use:** Build a AI-agent dashboard with expandable tool runs, approval controls and loading states.

### 2. Remotion Skills

**Repository** [remotion-dev/skills](https://github.com/remotion-dev/skills)  
**Stack:** AI agent skills · React video

**Purpose:** Instructions for coding agents working with Remotion: creating compositions, timing scenes, adding captions and rendering programmatic video. This repository contains skills, not the rendering engine itself.

**Upstream example** [Agent Skills guide](https://www.remotion.dev/docs/agents/skills) — the upstream `/remotion-create` and `/remotion-captions` examples demonstrate video creation and captioning.  

**Practical use:** Generate a short intro for an IT YouTube video and render an animated CI/CD report.

**Getting started:** `npx skills add remotion-dev/skills` (review the skills first).

### 3. Motion (formerly Framer Motion)

**Repository** [motiondivision/motion](https://github.com/motiondivision/motion)  
**Stack:** React · JavaScript · Vue

**Purpose:** Animation library for interface transitions, springs, gestures, drag interactions, layout changes and scrolling effects.

**Upstream example** [Official examples](https://motion.dev/examples) — the repository also illustrates animating a React element with `motion.div`.  

**Practical use:** Animate modal openings, sortable cards and active buttons while respecting reduced-motion preferences.

**Getting started** `npm install motion`

### 4. Lottie Web

**Repository** [airbnb/lottie-web](https://github.com/airbnb/lottie-web)  
**Stack:** JavaScript · Lottie JSON

**Purpose:** Browser player for vector animations exported from design tools such as After Effects via Bodymovin. It renders animation data rather than authoring arbitrary scenes from scratch.

**Upstream example** [Upstream CodePen collection](https://codepen.io/collection/nVYWZR/) — Bodymovin animation examples; [README demo](https://github.com/airbnb/lottie-web#demo).  

**Practical use:** Show an animated success checkmark, onboarding illustration or loading indicator using an authorized JSON asset.

**Getting started** `npm install lottie-web`

### 5. Anime.js

**Repository** [juliangarnier/anime](https://github.com/juliangarnier/anime)  
**Stack:** JavaScript · CSS · SVG

**Purpose:** Flexible animation engine for HTML, CSS, SVG and other JavaScript-driven visual properties; supports timelines, staggering and easing.

**Upstream example** [README usage example](https://github.com/juliangarnier/anime#usage) — multiple squares move and rotate with staggered timing; [documentation](https://animejs.com/documentation).  

**Practical use:** Reveal dashboard statistics one by one or animate an SVG network diagram.

**Getting started** `npm install animejs`

### 6. Motion Canvas

**Repository** [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas)  
**Stack:** TypeScript · 2D motion graphics

**Purpose:** Code-first animation framework with a visual preview editor and generator-based scene timing. Suitable for precise explanatory motion graphics.

**Upstream example** [Quickstart](https://motion-canvas.io/docs/quickstart/) — build and preview a small animated scene with the editor; [source repository](https://github.com/motion-canvas/motion-canvas).  

**Practical use:** Visualize a data flow or API request sequence in a technical tutorial.

**Getting started** `npm init @motion-canvas@latest`

### 7. Manim Community

**Repository** [ManimCommunity/manim](https://github.com/ManimCommunity/manim)  
**Stack:** Python · Educational video

**Purpose:** Python framework for rendering mathematical and educational animations with programmatically defined scenes, shapes, graphs and formulas.

**Upstream example** [Example Gallery](https://docs.manim.community/en/stable/examples.html) — rendered scenes with source code; the upstream README includes a square-to-circle transformation.  

**Practical use:** Explain binary search, sorting, probability distributions or gradient descent for Python and Data Science lessons.

**Getting started** [Installation guide](https://docs.manim.community/en/stable/installation.html)

### 8. Two.js

**Repository** [jonobr1/two.js](https://github.com/jonobr1/two.js)  
**Stack:** JavaScript · 2D graphics

**Purpose:** A 2D scene API for drawing and animating geometric objects with SVG, Canvas or WebGL rendering.

**Upstream example** [Examples gallery](https://two.js.org/examples/) — the README also demonstrates a rotating planet-and-moon group.  

**Practical use:** Build animated diagrams, decorative generative shapes and interactive process visualizations.

**Getting started** `npm install two.js`

### 9. Konva

**Repository** [konvajs/konva](https://github.com/konvajs/konva)  
**Stack:** JavaScript · Canvas · Interactive editors

**Purpose:** Canvas scene-graph library for interactive shapes, dragging, transformations, events, animations and exporting graphics.

**Upstream example** [Official demos](https://konvajs.org/docs/sandbox/) — Canvas Editor, Flowchart, Image Labeling and Multiplayer Whiteboard.  

**Practical use:** Build a drag-and-drop system architecture editor with movable nodes, connections and image export.

**Getting started** `npm install konva`

### 10. TweenJS

**Repository** [CreateJS/TweenJS](https://github.com/CreateJS/TweenJS)  
**Stack:** JavaScript · Tweening

**Purpose:** CreateJS library for interpolating numeric and CSS properties and building animation sequences through chained operations. Particularly useful in CreateJS/EaselJS projects.

**Upstream example** [README example](https://github.com/CreateJS/TweenJS#example) — move an object, pause, fade it out and invoke a callback.  

**Practical use:** Animate a sprite or an object in a Canvas-based training simulator. For new projects, compare with actively maintained alternatives.

### 11. LUME

**Repository** [lume/lume](https://github.com/lume/lume)  
**Stack:** Web Components · CSS3D · WebGL

**Purpose:** Toolkit for declaratively building interactive 3D and 2D scenes with custom HTML elements, powered by CSS3D and WebGL.

**Upstream example** [Hello World example](https://docs.lume.io/examples/hello-world/) — start with LUME scene elements; [repository](https://github.com/lume/lume).  

**Practical use:** Create an interactive 3D product preview or a spatial visualization of infrastructure nodes.

**Getting started** `npm install lume`

### 12. gifenc

**Repository** [mattdesl/gifenc](https://github.com/mattdesl/gifenc)  
**Stack:** JavaScript · GIF encoding

**Purpose:** Low-level GIF encoder that accepts indexed frames and palettes. It assembles GIF files from pixel data; it does not draw the source frames. Best suited to flat graphics rather than photorealistic footage.

**Upstream example** [Node.js encoding example](https://github.com/mattdesl/gifenc/blob/main/test/encode_node.js) and [README example](https://github.com/mattdesl/gifenc#example) for encoding RGBA data.  

**Practical use:** Export a generated loading animation, animated test-result badge or a looping visualization as a GIF.

**Getting started** `npm install gifenc`

### 13. Shifty

**Repository** [jeremyckahn/shifty](https://github.com/jeremyckahn/shifty)  
**Stack:** TypeScript · Tweening

**Purpose:** Framework-independent tweening engine with timing, easing, playback control and Promise-based sequencing. The application decides how each interpolated state is rendered.

**Upstream example** [Getting Started](https://jeremyckahn.github.io/shifty/doc/pages/tutorials/getting-started.html) — the upstream README moves and scales an element in successive tweens.  

**Practical use:** Smoothly update a custom chart's values or animate calculated positions in a simulation.

**Getting started** `npm install shifty`

### 14. Ola

**Repository** [franciscop/ola](https://github.com/franciscop/ola)  
**Stack:** JavaScript · Real-time numeric interpolation

**Purpose:** Small library for smoothly following changing numeric targets, including arrays and multiple coordinates. It interpolates values; the caller handles rendering.

**Upstream example** [Upstream examples](https://github.com/franciscop/ola#ola) — a circle smoothly follows clicked coordinates; README GIFs link to live examples.  

**Practical use:** Smooth changing monitoring metrics, progress indicators or cursor-following objects.

**Getting started** `npm install ola`

## Working with AI agents

Choose the tool based on your output rather than installing all 14 repositories. AffectUI and Remotion Skills offer agent-oriented resources; most other entries are application libraries, not automatic agent upgrades. Before installing a skill, inspect the instructions and dependencies. For interface animations, keep motion purposeful, respect `prefers-reduced-motion`, test keyboard interactions, and check performance. Review library and asset licenses, particularly for commercial use and paid add-ons.

> Build an original React dashboard with accessible tool-call cards. Use Motion for layout transitions and AffectUI for suitable agent components. Respect reduced-motion settings. Read the official documentation, implement and test the result, and explain which dependencies were needed.

## Sources

- Discovery: shared Threads screenshots by [@felixleezd](https://www.threads.com/@felixleezd). The original post URL was not visible, so the abbreviated addresses were cross-checked against the [matching published list](https://news.sulat.com/2026/12/15/animation-repos/) and individual upstream repositories.
- The examples above link to upstream projects; the practical use cases are suggestions, not claims that those demos already ship with the libraries.
