```text
       _                             _                                             
 _ __ | | __ _ _   _                (_)___        __ _  __ _ _ __ ___   ___  ___ 
| '_ \| |/ _` | | | |_____ _____    | / __|_____ / _` |/ _` | '_ ` _ \ / _ \/ __|
| |_) | | (_| | |_| |_____|_____|   | \__ \_____| (_| | (_| | | | | | |  __/\__ \
| .__/|_|\__,_|\__, |              _/ |___/      \__, |\__,_|_| |_| |_|\___||___/
|_|            |___/              |__/           |___/                           
```

# play-js-games

Play live: [https://vm-64.github.io/play-js-games/](https://vm-64.github.io/play-js-games/)

**play-js-games** is a fast, ad-free browser arcade packed with games, progression, local multiplayer, and interactive learning tools. The whole site is built from scratch with plain HTML, CSS, and JavaScript. No frameworks, no servers, no logins, and no ads. Everything runs right in your browser.

---

## Games

The hub has a growing lineup of built-in games plus support for standalone HTML5 canvas games. Each one is quick to jump into and connects to a real math or CS idea:

- **Free Draw:** A timed drawing game (15s to 90s) where a built-in judge grades your sketch based on color, coverage, stroke detail, and balance.
- **Target Rush:** An aim and trajectory challenge with wind, launch angles, and smooth physics.
- **Guess The Number:** Classic high-low guessing where the smartest strategy is binary search.
- **Coin Flip:** A streak and probability game built around random trials.
- **Guess The Password:** A logic puzzle about cracking patterns and narrowing down guesses.
- **Cookie Clicker:** An incremental game with upgrades and growing curves.

---

## Hub and Features

It started as a simple game page and grew into a full arcade platform, all running offline on your own device:

- **AI Bots:** Play against three bot levels (Casual, Smart, and Pro) with different play styles.
- **Daily Challenges and Seeded Races:** Share a seed code with friends so everyone plays the exact same random run, with no server needed.
- **Local Tournaments:** Set up 2-to-8 player brackets on one screen.
- **Score Proof Codes:** Generate a quick verification code after a run so friends can check high scores offline.
- **Coins, Quests, and Streaks:** Earn coins, keep a daily streak going for multipliers, unlock shop items, and check a Wrapped summary of your stats.
- **Customization:**
  - Remap your keyboard controls anytime.
  - Toggle synthesized sound effects.
  - Pick from five visual themes: Midnight Slate, Clean Paper Light, Warm Terracotta, Classic Scholar, and Auto-Adapt.

---

## Extra Tools Under the Hood

- **Study Mode (`?mode=study`):** Switches the site into a clean view comparing how the games work under the hood, with interactive walkthroughs.
- **Live Stats Overlay:** An optional viewer that tracks FPS, page size, Big-O curves, and play time while you play.
- **Sandboxed Game Loader:** Keeps standalone canvas games isolated, responsive, and easy to control.
- **Smart Storage and Caching:** Automatically keeps your progress safe even if a browser restricts storage, and caches data locally so the site stays fast.
- **Built-In Self-Test:** Includes a quick checker confirming the site loads zero external scripts or stylesheets.

---

## Privacy

The site is designed to stay simple and private:

- No accounts, logins, cookies, analytics, or ads.
- Safe username filtering to keep displays clean and private.
- All progress stays inside your own browser, with one-click JSON save export, import, and full reset options.

---

## Feedback

If you play around with the site and find a bug, think of a fun game idea, or want to suggest an improvement, feel free to open an issue in this repo.
---

## Security

- **Client-Side Only:** Everything runs locally in your browser with no backend server, no accounts, and no external scripts or stylesheets.
- **No Sensitive Data:** Do not enter personal information into player handles, exported save files, or public GitHub issues.
- **Reporting Issues:** If you find a security bug or vulnerability, please open an issue on this repository (or use GitHub's private security reporting tab if you prefer not to post it publicly).

---

## Terms of Use

- **Provided As Is:** This site and source code are shared as is, with no warranties or guarantees of uptime or error-free performance.
- **Local Saves:** Progress, coins, and settings are stored inside your own browser. Clearing your browser data, switching devices, or using private browsing can erase them, so use the JSON export option to back up anything you want to keep.
- **Fair Use:** Please do not use this project, its forks, or shared score codes to spam, impersonate others, or mislead anyone.
- **Code License:** If you want to fork, modify, or reuse the code, please follow the license listed in this repository.
