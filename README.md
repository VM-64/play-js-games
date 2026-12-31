play-js-games




I built play-js-games because most web games that actually work at school are loaded with sketchy ads, trackers, or broken external links. Everything here is written from scratch in plain HTML, CSS, and JavaScript—no external libraries, no backend servers, and no accounts—and it doubles as a live Computer Science visualizer so you can see the algorithms running behind the games.
• Play the Arcade: https://vm-64.github.io/play-js-games/
• AP CS & Algorithms Reference Lab: https://vm-64.github.io/play-js-games/?mode=study

The Games (All 6 Live)

Every game is playable right in the browser and ties into a core CS or math concept:
• Free Draw: A timed sketching canvas (15s to 90s rounds) graded by a custom O(W × H) pixel-buffer judge that looks at coverage curves, stroke complexity, color variety, 3×3 grid balance, and detail variance.
• Target Rush: A fast-paced aim and trajectory challenge using delta-time physics, wind vectors, and launch angles.
• Guess The Number: High-low number deduction against AI bots (O(log N) binary search).
• Coin Flip: Streak guessing and probability simulator (O(1) Bernoulli trials).
• Guess The Password: Logic and pattern-cracking puzzle (combinatorial search-space reduction).
• Cookie Clicker: Incremental resource management and compounding upgrade scaling.

Arcade & Multiplayer Features

• 3 AI Bot Tiers: Play against Casual, Smart, or Pro bots with different decision logic.
• Daily & Custom Seeds: Uses a 32-bit Mulberry32 generator so you and your friends can play the exact same random seed without needing a server.
• Hot-Seat Brackets: Run 2-to-8 player local elimination tournaments on one laptop or Chromebook.
• Proof Codes, Ghosts & Wrapped: Watch replay ghosts of past runs, go for 3-star mastery targets, generate checksum proof codes to prove your high scores to friends, and download PNG or text summary cards.
• Custom Controls & Themes: Remap your keybinds anytime, toggle Web Audio synth sound effects, and switch between 5 themes (Midnight Slate, Clean Paper Light, Warm Terracotta, Classic Scholar, and clock-based Auto-Adapt).

How It Works Under the Hood

I wanted to see how much real-time profiling, competition, and CS tooling I could pack into a pure client-side site with 0 external packages:
• Live Big-O Sparkline X-Ray: An expandable overlay that tracks real-time FPS, Big-O complexity curves (O(1), O(log N), O(W × H)), DOM node counts, and session time while you play.
• AP CS & Algorithms Reference Lab (?mode=study): Hides all the arcade stuff and opens a sortable complexity table alongside interactive code-to-canvas walkthroughs (Seed Init → State Transition → Heuristic / Bound).
• Sandboxed Student Game Bridge:
