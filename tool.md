---
title: "GateStack"
source: "https://github.com/HansHugli/GateStack"
summary: "A teaching simulator of a simple 32-bit computer, with an assembler, a visual debugger and a video screen, in the browser or as a desktop app."
updated: "2026-11-27"
---

# GateStack

## What it does

GateStack simulates a small made-up 32-bit computer so you can see how a CPU works: 16 registers, 4 MB of RAM, an ALU, a console and a 256 x 256 colour screen. You write a program in its assembly language, assemble it, and step through it or run it at full speed while the registers, memory, ALU and data bus are drawn live. It runs in a browser or as an Electron desktop app. The CPU exists twice, as a fast Rust core compiled to WebAssembly and as a JavaScript copy, and tests keep the two in step.

## Features

- **Assembler**: two passes, with labels, hex, binary, decimal and character literals, DB/DW/DD data and strings, and error messages that say what was expected; Ctrl+Enter assembles and loads.
- **Editor**: the assembly code with its disassembly; edits to each sample are kept in the browser, and a program can be saved to or opened from an `.asm` file.
- **Samples**: grouped as Basics, Arithmetic, Console I/O, Data Structures and Video, from Add and Hello to Primes, Sort, a bouncing ball and Mandelbrot fractals.
- **Debugger**: Step (S or F10), Step Back up to 64 steps (B or F9), Run (R or F5), Pause (P, Esc or F6), Reset CPU keeping RAM (F8), Wipe RAM, and breakpoints.
- **CPU view**: the 16 registers and the flags, updated as the program runs.
- **Memory view**: a hex dump of RAM; click a cell to edit it, jump to the Code, Stack, back buffer, video and palette areas.
- **ALU and bus views**: the current ALU operation with its flags, and an animated picture of data moving between the parts.
- **Signal trace**: register values over time, drawn like an oscilloscope.
- **Video**: a 256 x 256 screen with 256 colours from a palette you set, double-buffered and flipped on vsync.
- **Console**: `OUT` prints to a terminal pane, `IN` waits for typed input and then carries on.
- **Faults**: an unknown instruction or a 32-bit access past the end of RAM stops the CPU with a clear message.
- **Speed**: from 1 cycle per frame up to MAX.
- **Engine switch**: a toolbar button switches between the Rust/WebAssembly and the JavaScript engine; JavaScript is used when no WebAssembly build exists.
- **Help**: press ? for the instruction reference and the shortcuts; the full reference is in `REFERENCE.md`.

## How to run it

- Browser, no Rust needed: `cd web`, `npm install`, `npm run dev`, then open `http://localhost:3000`. It runs on the JavaScript engine.
- With the Rust core: install Rust, the `wasm32-unknown-unknown` target and `wasm-pack`, then `npm run build:wasm` in `web/` before `npm run dev`. A fresh clone needs this before `npm run build` or `tsc`, because `web/src/wasm/` is generated.
- Desktop app from the code: `npm run electron:dev` in `web/`.
- Tests: `npm install` then `npm test` at the repo root (Rust core tests, the WebAssembly build, Vitest for the assembler, samples and both engines in lockstep, and `tsc`).
- Build: `npm run electron:build:win` in `web/` makes the Windows installer in `web/release/`; `electron:build:mac` and `electron:build:linux` exist too. `npm run build` at the root builds the WebAssembly core and the Windows installer.
- Release: conventional commits, then `npm run release` at the root; `npm run ship` releases, builds and pushes. One version number covers the root, `web/package.json` and the Rust crate.
- Windows helper scripts for setup, dev and build are in `scripts/`.

## Where its data lives

- Your edits to the samples and the last chosen sample are kept in the browser's local storage (`gatestack.edits.*`), in the app's own storage for the desktop app. If storage is blocked, the app works without it.
- Programs you save are `.asm` files wherever you put them.
- RAM, registers and the screen live in memory only; closing the app loses them.
- In git: the Rust core (`core/`), the web app (`web/src`), the Electron files, docs and design notes (`content/`). Not in git: `web/src/wasm/`, `web/dist/`, `web/release/`, `core/target/`, `node_modules/`.

## Limits and privacy

- Fully offline: the app makes no network requests. The desktop app opens links in the system browser.
- The computer is a teaching design, not a real CPU, and is simulated by behaviour, not gate by gate.
- Step Back reaches 64 steps at most.
- The Fractal Zoom host demo is drawn by JavaScript, not by the simulated CPU.
- The installers are unsigned. The macOS and Linux builds were not checked here.
