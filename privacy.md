# Privacy, Data Safety & Acceptable School Use

**play-js-games** is an open-source educational Computer Science platform developed by Vaibhav Madhurakavi (`@vm-64`) under the MIT License. It is designed for algorithm visualization, AP Computer Science study, and authorized classroom or study-hall use.

---

## 1. Zero-PII & Zero-Tracking Guarantee

* **No User Accounts:** The platform requires no logins, email addresses, passwords, or student IDs.
* **Zero Third-Party Requests:** Contains zero advertisements, zero tracking cookies, zero analytics scripts, and zero external CDNs. Once loaded, the application executes 100% locally in the browser.
* **Device-Local Storage Only:** High scores, local metrics, and preferences remain strictly on the user's device. No gameplay data is ever transmitted to a backend server.
* **Automated Handle Sanitization:** Custom player handles automatically filter out email formats, spaces, numeric ID patterns, and profanity.

---

## 2. Built-In Classroom Controls

To support distraction-free learning and school compliance, the platform includes dedicated academic modes:

* **AP CS Study Lab (`?mode=study`):** Launches directly into the sortable Algorithm Complexity Comparison Matrix and interactive code-to-canvas walkthroughs with all game elements hidden.
* **Low-Stimulus Mode (`\` key):** Instantly reduces visual motion and color contrast for quiet study environments.
* **Clean Projector Demo (`?clean=1`):** Opens a fresh, uncached session ideal for classroom demonstrations.
* **Classroom Break Timer (`5m` / `10m`):** Built-in session timer to encourage responsible time management during study hall.

---

## 3. School Network & Hardware Respect

* **Bandwidth & Rate-Limit Friendly:** Caches repository metadata locally for 20 minutes to prevent excessive requests from shared school IP addresses.
* **Chromebook Safe:** Gracefully handles locked guest ChromeOS storage restrictions without throwing browser errors or bypassing school network policies.
