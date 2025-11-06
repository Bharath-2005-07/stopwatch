# ⏱️ Enhanced Stopwatch

This project implements a fully functional, enhanced stopwatch application using pure HTML, CSS, and JavaScript.

It features standard timing controls, lap recording with persistence, and a modern theme-switching capability.

## ✨ Features

* **Accurate Timing:** Uses `Date.now()` for millisecond-level precision.
* **Start/Pause/Reset:** Standard stopwatch controls.
* **Lap Recording:** Capture the time at any point during the countdown.
* **Persistence:** Saved laps are stored in **Local Storage** so they remain after a page refresh.
* **Dark Mode:** A theme switcher allows toggling between a light, bright theme and a dark, modern theme.

## 🚀 How to Use

Since this project is written entirely in front-end code (HTML, CSS, JS), you can use it immediately:

1.  **View Live:** If you host the `index.html` file on any web server, it will run directly in the browser.
2.  **Local Test:** You can simply open the `index.html` file directly from your file explorer in any modern web browser.

### Controls:

| Button | Action | Notes |
| :--- | :--- | :--- |
| **Start / Pause** | Starts or pauses the timer. | Toggles between the two states. |
| **Reset** | Stops the timer, sets time to `00:00:00`, and **clears all recorded laps**. | Clears local storage for laps. |
| **Lap** | Records the current time to the lap list. | Only works when the timer is **running**. |
| **Dark Mode** | Toggles the visual theme. | Switches between a light/blue/crimson theme and a dark theme. |

## 💾 Code Structure

The application is entirely contained within a single `index.html` file:

* **HTML:** Defines the structure (display, buttons, lap list).
* **CSS (`<style>` tag):** Provides styling, including a dedicated `.dark` class for theme switching.
* **JavaScript (`<script>` tag):** Contains all the logic for timing, interval management (`setInterval`), display formatting, and theme/lap management using `localStorage`.

---
*This project was created by **Bharath-2005-07**.*
