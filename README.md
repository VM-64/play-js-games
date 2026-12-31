```text
       _                             _                                             
 _ __ | | __ _ _   _                (_)___        __ _  __ _ _ __ ___   ___  ___ 
| '_ \| |/ _` | | | |_____ _____    | / __|_____ / _` |/ _` | '_ ` _ \ / _ \/ __|
| |_) | | (_| | |_| |_____|_____|   | \__ \_____| (_| | (_| | | | | | |  __/\__ \
| .__/|_|\__,_|\__, |              _/ |___/      \__, |\__,_|_| |_| |_|\___||___/
|_|            |___/              |__/           |___/                           
```


👋 Why I Built This

Most browser games that actually load on school laptops are packed with trackers, annoying ads, or broken links. I built play-js-games from scratch in pure HTML, CSS, and modern JavaScript so anyone can play fast, clean mini-games in their browser—while also seeing the real Computer Science algorithms running underneath each game.
There are no external packages, no backend servers, and no accounts. Everything runs 100% inside your browser.

🎮 All 6 Live Games

Every game is playable right away and connects to a core math or computer science concept:
1. 🎨 Free Draw — A timed sketching board (15s to 90s rounds) graded by a custom pixel-buffer judge that evaluates coverage, stroke complexity, color variety, 3×3 grid balance, and detail variance.
2. 🎯 Target Rush — An aim and trajectory challenge built around delta-time physics, wind vectors, and launch angles.
3. 🔢 Guess The Number — High-low number deduction where optimal play follows binary search (O(log N)).
4. 🪙 Coin Flip — Streak guessing and probability simulator modeling constant-time random trials (O(1)).
5. 🔐 Guess The Password — A logic and pattern-cracking puzzle focused on narrowing down search spaces.
6. 🍪 Cookie Clicker — Classic incremental resource game demonstrating state updates and compounding upgrade curves.

🏆 Arcade Hub & Multiplayer Modes

Beyond single-player runs, the arcade includes a full progression and competition system powered entirely on your device:
• 🤖 Three AI Bot Levels: Race head-to-head against Casual, Smart, or Pro bots with different decision logic.
• 🌱 Seeded Races & Daily Challenges: Uses a 32-bit deterministic generator so you and your friends can play the exact same random seed or daily challenge without a server.
• 🥊 Hot-Seat Brackets: Set up 2-to-8 player local elimination tournaments on one screen using filtered safe handles.
• 🧾 Verifiable Proof Codes: Generate checksum codes after any run so friends can verify your high score offline.
• 🪙 Coins, Quests, Streaks & Wrapped: Keep a daily play streak alive for coin multipliers, complete quests, unlock custom accent colors in the shop, watch replay ghosts, earn 3-star ratings, and export shareable PNG or text Arcade Wrapped summary cards.
• 🎨 Themes, Audio & Controls: Remap keyboard shortcuts anytime, toggle procedural Web Audio synth sound effects, and switch between 5 visual themes (Midnight Slate, Clean Paper Light, Warm Terracotta, Classic Scholar, and clock-based Auto-Adapt).

⚙️ How It Works Under the Hood

• 📊 Live Complexity Profiler: An expandable overlay that monitors real-time frame rates (FPS), Big-O curves, DOM node counts, and session duration while you play.
• 📚 Distraction-Free Study Mode (?mode=study): Strips away all arcade elements to show a sortable algorithm comparison table and interactive code-to-canvas walkthroughs (Seed Init → State Transition → Heuristic / Bound).
• 🛡️ Sandboxed Game Wrapper: Isolates standalone HTML5 canvas projects inside a safe iframe that intercepts blocking dialog popups, applies responsive styling (Enhanced or Raw), blocks right-click hijacks, and forwards keystrokes cleanly.
• 🏫 School Network Rate-Limit Protection: Shared school networks put hundreds of students behind one public IP, quickly hitting the GitHub API limit (60 req/hr). I solved this with 20-minute local caching, 3-second request timeouts, static fallbacks, and a manual ↻ Sync button.
• 💻 Locked Chromebook Storage Fix: Guest ChromeOS profiles throw a SecurityError the moment JavaScript touches window.localStorage. I wrapped the storage getter itself with an automatic in-memory fallback so nothing crashes on restricted school devices, plus added a live storage byte inspector and quota tester.
• 🧪 Built-In Self-Test Audit: Inside the printable Architecture Brief, there is a live unit-test runner that checks the page to prove zero external scripts or stylesheets are loaded.

🔒 Privacy, Security & School Safety

This site was built specifically to be safe for authorized study halls, classroom demos, and school-managed Chromebooks:
• Zero Personal Data: No accounts, logins, cookies, third-party analytics, or ads. Username tools automatically reject emails, student IDs, spaces, and profanity.
• 100% Device-Local Storage: All coins, quests, scores, and unlocks stay strictly inside your browser, with one-click JSON save export/import and full data reset options.
