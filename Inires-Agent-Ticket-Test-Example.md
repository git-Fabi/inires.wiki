### Ticket Title:

**Build a Local-Only Tetris Game in the Browser**

---

### Description:

Develop a browser-based Tetris game using only client-side technologies. The game must run locally without requiring a web server—users should be able to launch the game by opening `index.html` directly in a modern browser.

The app should replicate core Tetris gameplay, including falling blocks, rotation, line clearing, and score tracking. The interface must be intuitive and playable with standard keyboard controls.

---

### Goals:

* Run fully offline — accessible via the `file://` protocol.
* Built using **only** HTML, CSS, and vanilla JavaScript.
* Fully functional Tetris mechanics:

  * Falling Tetrominoes (all 7 types)
  * Movement and rotation (keyboard controls)
  * Line detection and clearing
  * Score tracking and display
  * Game over handling
* Responsive layout suitable for desktop browsers.
* Minimal UI with a visible score, next-piece preview, and restart/start button.

---

### Restrictions:

* No external libraries or frameworks (e.g., no React, jQuery, etc.).
* No build tools or package managers (pure static files).
* No server dependencies or APIs.

---

### 🧪 Optional Enhancements (if time permits):

* Hold-piece functionality
* Increasing difficulty/speed over time
* Pause/resume button
* Simple sound effects (toggleable)
* Dark/light theme toggle

---

### ✅ Acceptance Criteria:

* Game launches by opening `index.html` with no setup.
* Basic Tetris gameplay is functional and bug-free.
* Game resets correctly and updates score properly.
* Code is modular, readable, and commented where appropriate.
* Works on latest versions of Chrome, Firefox, and Edge.
