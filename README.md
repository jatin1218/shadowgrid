# ShadowGrid · Stealth Guard Search AI

**Stage 1 · Architecture and technology choices**  
Jitendra Vishwakarma · Mentor Hanish Patil · 15 Dec 2026 – 31 Mar 2027

ShadowGrid is a browser game in which four guards use sightings, sounds and radio reports to search for a hidden player. Press **H** to inspect the team's current guesses. This document describes the planned build. The playable game and measured results belong to later stages.

## Technology choices

| Tool or method | Role | Why it fits ShadowGrid |
| --- | --- | --- |
| HTML5 and CSS | Level selection, mode switch, instructions and results | Native buttons support keyboard input. CSS keeps menus readable as the board changes size. |
| JavaScript ES modules | Game loop, movement, sensors and round rules | Small modules keep the rules independently testable and run without a build server. |
| Canvas 2D | Grid, walls, guards, sight cones, labels and heatmap | One coordinate system keeps every overlay aligned with the cells used by the simulation. |
| Web Worker and structured messages | Guard decision process | A worker has its own memory. A small, reviewed message format limits what the AI can learn about the player. |
| JSON maps | Walls, starts, patrol routes, hiding cells and exit | The same data drives rendering, collision checks and level validation. |
| Breadth-first search (BFS) | Shortest paths, hearing distance and escape checks | Every legal step costs one. BFS finds shortest routes around walls and identifies disconnected areas. |
| Finite state machines | One controller per guard | Each transition has a trigger that can be tested and shown as a live label. |
| Weighted grid | Shared suspicion heatmap | Splitting weight across legal moves makes every change traceable to elapsed time or a clue. |
| Browser test page and JavaScript assertions | Fixed maps and recorded observation sequences | Repeatable cases reveal wall leaks, duplicate alerts and decisions that depend on hidden movement. |
| CSV and Google Sheets | Round records and comparison tables | Export anonymous results after play and check counts and times without adding a database. |
| Git, GitHub and GitHub Pages | Version history, review and static hosting | A tagged version links each test session to the exact game files used during the experiment. |

## How the modules connect

1. The main thread loads a level and sends the worker a copy of walkable terrain, guard routes and rules. Player spawn and current position stay on the main thread.
2. On a fixed tick, the world applies input. A guard and player occupying the same tile ends the round in capture. Reaching an unoccupied exit wins. Check contact after each movement phase.
3. Sensors compute visible cells from guard positions, facing and walls. Hearing uses distance from a sound source. The worker receives only permitted observations, guard poses, mode and tick.
4. A simulated radio broadcasts each new report once. A guard with direct sight chases. Other guards respond to the report. Smart guards keep searching after sight breaks. Simple guards stop after losing sight or inspecting a reported cell.
5. The worker returns a proposed step and state per guard plus the shared heatmap. The world checks moves and resolves conflicts in guard ID order. Canvas draws the result. H never changes a worker input.

## Proposed repository structure

| Path | Responsibility |
| --- | --- |
| `index.html`, `styles.css` | Menus, board, controls and results |
| `levels/*.json` | Warehouse, courtyard and maze layouts |
| `src/main.js`, `src/world.js` | Round lifecycle, keyboard input, movement and outcomes |
| `src/sensors.js` | Sight, sound and outgoing observation fields |
| `src/ai/worker.js`, `src/ai/radio.js` | Worker entry point and report delivery |
| `src/ai/belief.js`, `src/ai/guard.js` | Suspicion weights, target allocation and state transitions |
| `src/grid.js` | Pure grid operations and BFS with no access to live entities |
| `src/render.js`, `src/results.js` | Drawing, replay evidence and CSV export |
| `tests/index.html` | Automated checks for sensors, paths and decision isolation |

## Play-test protocol

Use anonymous IDs P01–P10. Give each participant the same five map and start combinations in both modes. Rotate the repeated maps across players. Alternate which mode comes first. Keep H off during timed trials and review heatmaps in replay.

Record participant ID, build version, round number, level, mode, outcome, duration in seconds and capture time in seconds. Leave capture time blank for escapes. Each player contributes ten rounds, giving 100 rounds in total.

- Calculate catch rate as captures divided by rounds in that mode. Report each player's result and the overall rate.
- Report median capture time alongside the number of captures. If nobody is caught, report the median as unavailable.
- Compare the complete strategies. To isolate the effect of radio or sound, run separate matched trials with one feature disabled at a time.

## Stage 1 effort estimate

| Planning activity | Hours |
| --- | ---: |
| Define the player journey and round rules | 3 |
| Specify components, messages and data ownership | 5 |
| Design guard states, search and the simple baseline | 4 |
| Draw the user flow and system diagram | 3 |
| Select tools and outline the repository | 2 |
| Plan verification and review the submission | 3 |
| **Total planned** | **20** |

## Project materials

The architecture PDF contains the proposed AI interface and acceptance checks. The diagram image combines the user flow and the system diagram.

[EdQuest project brief](https://cdn.edquest.app/edquest/documents/2026-12/1797240299008-0700a452-810d-492f-9f0a-bba9277add5b-65a2zp)
