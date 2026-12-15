
<div align="center">

# 🕯️ GOLDEN ARCS

### A Victorian manor mystery where every clue has a cost

**Search the rooms. Follow the staff. Catch the liar.**

*A short, atmospheric investigation game set inside an old house on a frozen winter night.*

</div>

---

<p align="center">
  <a href="https://github.com/shivangichaudhary-cse/Golden-Arcs"><img src="https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"></a>
  <a href="https://github.com/shivangichaudhary-cse/Golden-Arcs"><img src="https://img.shields.io/badge/CSS-3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"></a>
  <a href="https://github.com/shivangichaudhary-cse/Golden-Arcs"><img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Status-Playable-success?style=for-the-badge" alt="Playable status">
</p>

---

## 📖 About

**Golden Arcs** is a browser-based detective game inspired by classic mystery cases and Gothic manor stories.

Lady Harriet Arc is found dead behind a locked study door. The household insists it was natural, but the evidence suggests otherwise. You arrive as Inspector Hale with limited time, a case file, and just enough opportunity to question the four people in the house:

- **Mr. Pemberton** - the long-serving butler
- **Nell** - the nervous housemaid
- **Tobias Reed** - the head gardener
- **Chef Marco** - the guarded head chef

Explore the manor, collect physical clues, interview suspects, hide in rooms, and catch someone moving evidence. One wrong accusation is a setback. **Three wrong accusations end the case.**

The entire game runs from a single `index.html` file. It uses no game engine or external JavaScript framework.

---

## ✨ Features

- 🏚️ **Interactive manor** - Travel through a cutaway view of the study, library, kitchen, greenhouse, bedrooms, attic, basement, and more.
- 🔍 **Clickable evidence** - Search desks, fireplaces, cupboards, pots, mats, beds, and other objects.
- 🕰️ **Four parts of the day** - Investigate during the Morning, Afternoon, Evening, and Night.
- 🎯 **Action-based time system** - Each phase provides five actions for searching, questioning, hiding, or waiting.
- 👀 **Hide-and-watch mechanics** - Select a room, hide in it, and wait for a suspect to move evidence.
- 🗣️ **Character interviews** - Ask each suspect about the gala, Harriet, the staff, and their whereabouts.
- 📓 **Detective notebook** - Review collected evidence, investigation events, suspicion leads, and alibis.
- 🎭 **Animated cutscenes** - Custom SVG scenes introduce the case and dramatize catches and confession endings.
- 🌙 **Atmospheric presentation** - Switches to a darker, flickering night theme with period-styled UI and animated characters.
- ⚖️ **Three-strike accusation system** - Accusations must be supported by the complete case and at least two conversations.
- 🔀 **Replayable investigation** - Evidence movement and some timing changes make later investigations feel different.
- 📱 **Responsive layout** - The interface adapts to desktop and smaller screens.

---

## 🖼️ Screenshots

> Place your images in `demo/assets/img/`. The example paths below are ready for your own screenshots.

<p align="center">
  <img src="./demo/assets/img/home.png" alt="Golden Arcs opening screen" width="800">
</p>

<p align="center">
  <img src="./demo/assets/img/gameplay.png" alt="Golden Arcs room investigation" width="800">
</p>

<p align="center">
  <img src="./demo/assets/img/notebook.png" alt="Golden Arcs detective notebook" width="800">
</p>

---

## 🎮 How to Play

### Run locally

#### Option 1: Open directly

1. Clone the repository:

   ```bash
   git clone https://github.com/shivangichaudhary-cse/Golden-Arcs.git
   cd Golden-Arcs
   ```

2. Open `index.html` in a modern browser.

#### Option 2: Use a local server

Using Python only as a lightweight local server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

### Controls

- **Click** objects and interface buttons.
- Use the **left and right arrow keys** to move between rooms.
- Press **Escape** or **Backspace** to return from a close-up view.
- Use the **Rooms**, **Household**, and **Notebook** panels to navigate the investigation.
- Tap an animated scene to skip it.

### Investigation loop

1. Read the opening case file.
2. Explore rooms and search highlighted objects.
3. Save important evidence in the clue list and notebook.
4. Use **Household** to interview available suspects.
5. Hide in a room and wait for an overdue clue to move.
6. Build a complete case against a suspect.
7. Open the notebook and make an accusation.

Evidence can be moved or destroyed when the day advances. Do not assume that a clue will remain where it started.

---

## 🧠 Technical Concepts

### Core technologies

| Technology | Purpose |
| --- | --- |
| **HTML5** | Builds the screens, case file, room interface, notebook, overlays, and SVG containers |
| **CSS3** | Handles layout, period-inspired styling, night mode, animations, and responsive behavior |
| **JavaScript** | Controls game state, clues, phases, interviews, hiding, catches, verdicts, and endings |
| **SVG** | Provides the manor, rooms, suspects, animated characters, cutscenes, and object artwork |
| **DOM API** | Updates UI panels and renders new scene content dynamically |

### JavaScript concepts demonstrated

- State management with a centralized `fresh()` game-state object
- Collections using arrays, objects, and `Set`
- Conditional game logic and phase transitions
- Reusable functions for rendering rooms and interface panels
- Event listeners for navigation, searches, interviews, and time progression
- Dynamic template generation for SVG and HTML
- Timers and animation sequences using `setTimeout`
- Keyboard controls and room cycling
- Randomized hint timing
- Replay/reset behavior
- DOM style and class manipulation

### UI and animation concepts

- Custom SVG artwork instead of external image assets
- CSS keyframes for blinking, talking, flickering, walking, and cutscene motion
- A responsive cutaway view of the manor
- One-point-perspective room scenes
- Clickable SVG objects
- Overlay and modal states
- A page-turning detective notebook
- A dark night theme triggered by the game phase

---

## 🔄 Game Flow

```text
Opening cutscene
      ↓
Case-file introduction
      ↓
Enter the manor
      ↓
Search rooms and collect evidence
      ↓
Interview suspects ──── available by phase
      ↓
Hide and watch rooms
      ↓
Catch a suspect moving evidence
      ↓
Review clues and alibis in the notebook
      ↓
Advance to the next phase
      ↓
Morning → Afternoon → Evening → Night
      ↓
Make a supported accusation
      ↓
 Case solved ── or ── case goes cold
```

### Evidence logic

Each suspect has an associated set of required clues:

| Suspect | Required evidence |
| --- | --- |
| Tobias Reed | Half-burned will, mud/boot evidence, cut foxglove stems |
| Nell | Tonic bottle, scrap of apron cloth |
| Mr. Pemberton | Second set of books, library cabinet key |
| Chef Marco | Evidence from the stockpot, hidden bottle of port |

An accusation succeeds only when:

1. Every required clue for that suspect has been collected.
2. At least two topics have been discussed with that suspect.
3. The evidence and interview do not conflict with the case.

---

## 🗂️ Project Structure

```text
Golden-Arcs/
├── index.html          # Complete game: markup, styles, SVG artwork, and JavaScript
├── LICENSE             # MIT License
├── README.md           # Project documentation
└── demo/
    └── assets/
        └── img/        # Screenshots and demo images
```

---

## 🚀 Future Improvements

- [ ] Add more suspects and branching motives
- [ ] Introduce multiple endings and alternate culprits
- [ ] Add saved progress using `localStorage`
- [ ] Add sound effects and an optional ambient soundtrack
- [ ] Add difficulty modes and clue hints
- [ ] Add keyboard-accessible scene navigation
- [ ] Add a mobile-first touch interface
- [ ] Add tooltips and an onboarding tutorial
- [ ] Add evidence connections or a clue timeline
- [ ] Add a Python/Pygame or Python backend version
- [ ] Add automated tests for clue and verdict logic

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/improve-investigation
   ```

3. Make your changes and test the game in a browser.
4. Commit the update:

   ```bash
   git commit -m "Improve investigation mechanics"
   ```

5. Open a pull request.

Keep code changes focused and preserve the existing single-page structure unless the project is intentionally refactored.

---

## 👩‍💻 Author

**Shivangi Chaudhary**

- GitHub: [@shivangichaudhary-cse](https://github.com/shivangichaudhary-cse)

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

Copyright © 2026 Shivangi Chaudhary

