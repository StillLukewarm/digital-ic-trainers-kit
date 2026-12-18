# Digital IC Trainer Simulator (ML-222T Style)

A minimal, zero-dependency, browser-based **Digital IC Trainer Kit** simulator modeled after the **Micro Logics ML-222T**, built in a single standalone `index.html` file.

Built to practice Computer Organization & Architecture (COA) digital electronics lab experiments without needing physical hardware—and to let classmates wire, test, and share circuits directly in the browser.

**Live Simulator:** https://stilllukewarm.github.io/digital-ic-trainers-kit/

![Board Screenshot](screenshot.jpg)

## Board Modules
- **4× 16-pin ZIF Sockets:** Click any socket to insert or swap ICs. 14-pin ICs automatically align to terminals 1–7 and 10–16 (dimming unused terminals 8–9), with dedicated `+5V` and `GND` jacks per socket.
- **12× Logic Inputs:** Toggle switches (`1` = HIGH, `0` = LOW) with status LEDs and banana jacks.
- **12× Logic Outputs:** Indicator LEDs with input jacks.
- **Dual 7-Segment Display:** Supports both direct active-LOW segment inputs (`a–g`, `dt`) and BCD inputs (`A–D`).
- **TTL Clock & Mono Pulse:** Selectable `1 Hz`, `10 Hz`, and `100 Hz` square-wave clock with Run/Stop control, plus two debounced manual pulse buttons (`S1`, `S2`) with `Hi` and `Lo` outputs.
- **Power Supply:** Fixed `+5V` / `GND` jacks and a main `POWER` rocker switch.

## Supported ICs (11 Total)
Strictly scoped to the standard 74xx TTL ICs required for COA lab experiments:

| IC | Description | Pins | Common Lab Use |
| :--- | :--- | :---: | :--- |
| **7400** | Quad 2-input NAND gate | 14 | Half / Full Adder, async MOD-N reset |
| **7410** | Triple 3-input NAND gate | 14 | NAND-NAND logic, combining decoder outputs |
| **7404** | Hex Inverter (NOT gate) | 14 | Complemented MUX inputs, Johnson counter |
| **7408** | Quad 2-input AND gate | 14 | Sync counter logic, 7490 MOD-N reset |
| **74151** | 8-to-1 Multiplexer | 16 | 4-variable logic expressions |
| **74153** | Dual 4-to-1 Multiplexer | 16 | 4-variable logic, Full Adder & Full Subtractor |
| **74138** | 3-to-8 Line Decoder | 16 | Full Adder & Full Subtractor |
| **7476** | Dual J-K Flip-Flop (`~PRE`/`~CLR`) | 16 | Sync/Async MOD-N Up & Down counters, 3-stage async counter |
| **7490** | Decade (MOD-10) Ripple Counter | 14 | Asynchronous decade / MOD-N counters |
| **7495** | 4-bit Shift Register | 14 | Left/Right shift, SISO, SIPO, PIPO, Ring & Johnson counters |
| **7447** | BCD to 7-Segment Decoder (Active-LOW) | 16 | Driving the 7-segment display |

## Features
- **Click or Drag to Wire:** Smooth Bézier wires with auto-coloring (red for `+5V`, black for `GND`) or custom color swatches.
- **Real TTL Behavior:** Supports falling-edge triggering, asynchronous active-LOW overrides, floating-input-as-HIGH toggle, short-circuit shutdown (`+5V` to `GND`), and output-conflict detection.
- **Practice Modes:** Toggle **Auto-Power ICs** (skip `VCC`/`GND` wiring while learning, or turn it off for real exam prep) and **Pin levels** (red = HIGH, blue = LOW, amber = floating, purple = conflict).
- **Built-in Pinout Cheat Sheet:** Quick modal with DIP diagrams, truth tables, and lab wiring notes for all 11 ICs.
- **Save & Share Circuits:** Auto-saves to `localStorage`, exports/imports `.json` files, and generates shareable URL links.

![Pinout Cheat Sheet](cheatsheet.jpg)

## Controls
- **Insert / Swap IC:** Click any ZIF socket or its dropdown button.
- **Connect Wire:** Click one jack, then click another (or click-and-drag between jacks).
- **Delete Wire:** Click a wire to select it, then press `Delete` / `Backspace` or click the red `×` icon.
- **Inspect Pin:** Hover over any jack to see its pin number, signal name, and live logic level.

## Run Locally
No build step or server required:
1. Download or clone this repository.
2. Double-click `index.html` to open it in any modern browser.
