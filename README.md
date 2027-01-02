```text
       _                             _                                             
 _ __ | | __ _ _   _                (_)___        __ _  __ _ _ __ ___   ___  ___ 
| '_ \| |/ _` | | | |_____ _____    | / __|_____ / _` |/ _` | '_ ` _ \ / _ \/ __|
| |_) | | (_| | |_| |_____|_____|   | \__ \_____| (_| | (_| | | | | | |  __/\__ \
| .__/|_|\__,_|\__, |              _/ |___/      \__, |\__,_|_| |_| |_|\___||___/
|_|            |___/              |__/           |___/                           
```
<img width="2515" height="1231" alt="Screenshot 2027-01-01 202439" src="https://github.com/user-attachments/assets/eafcdca1-4967-43a8-be30-81f1c626609c" />

---

# play-js-games

Play live: [https://vm-64.github.io/play-js-games/](https://vm-64.github.io/play-js-games/)

I built **play-js-games** because I wanted a fast browser arcade with no ads, no logins, and no clutter. The whole thing is plain HTML, CSS, and JavaScript. No frameworks, no backend server, and no external packages. You just open the page and play.

---

## Games

There is a growing lineup of built-in games, plus a way to load standalone HTML5 canvas games. Each one is quick to jump into and ties back to a math or computer science idea:

- **Free Draw:** A timed drawing game (15s to 90s) where a built-in judge scores your sketch on color, coverage, stroke detail, and balance.
- **Target Rush:** An aim and trajectory game with wind, launch angles, and smooth physics.
- **Guess The Number:** Classic high-low guessing where the smartest way to play is binary search.
- **Coin Flip:** A streak and probability game built around random trials.
- **Guess The Password:** A logic puzzle about spotting patterns and narrowing down guesses.
- **Cookie Clicker:** An incremental game with upgrades and scaling curves.

---

## Hub and Features

What started as a simple game page turned into a full arcade hub, and everything still runs locally on your own device:

- Play against three levels of AI bots (Casual, Smart, and Pro), each with a different play style.
- Try daily challenges or share a seed code with friends so everyone gets the exact same random run, no server needed.
- Set up local 2-to-8 player tournament brackets on one screen.
- Generate quick proof codes after a run so friends can verify high scores offline.
- Earn coins, keep a daily streak going for multipliers, complete quests, unlock items in the shop, and check a Wrapped summary of your stats.
- Customize things how you like: remap your keyboard controls, toggle synthesized sound effects, and pick from five themes (Midnight Slate, Clean Paper Light, Warm Terracotta, Classic Scholar, and Auto-Adapt).

---

## Extra Tools Under the Hood

- Adding `?mode=study` to the URL switches the site into Study Mode, a clean view that compares how the games work with interactive walkthroughs.
- There is an optional live stats overlay that tracks FPS, page size, Big-O curves, and play time while you play.
- Standalone canvas games load inside a sandboxed wrapper to keep them isolated, responsive, and easy to control.
- Progress gets saved and cached smartly so the site stays fast and your saves do not break even if a browser restricts storage.
- There is also a built-in self-test that checks the page to confirm zero external scripts or stylesheets are loaded.

---

## Privacy

The site is meant to stay simple and private. There are no accounts, logins, cookies, analytics, or ads. Usernames go through a filter to keep things clean, and all of your progress stays inside your own browser. You can export your save as JSON, import it back, or wipe everything in one click.

---

## Feedback

If you play around with the site and run into a bug, have an idea for a new game, or think of something that could be cleaner, feel free to open an issue in this repo.

---

## Security

Everything runs strictly in your browser with no backend server, no accounts, and no external scripts or stylesheets. Please do not put personal info into player names, exported save files, or public GitHub issues. If you spot a security bug, open an issue in this repository (or use GitHub's private security reporting tab if you prefer not to post it publicly).

---

## Terms of Use

This site and source code are shared as is, with no guarantees of uptime or error-free behavior. Because saves live in your own browser, clearing browser data, switching devices, or using private browsing can erase them, so use the JSON export option to back up anything you want to keep. Please do not use this project, its forks, or shared score codes to spam, impersonate others, or mislead anyone. If you want to fork, modify, or reuse the code, just follow the license listed in this repository.
