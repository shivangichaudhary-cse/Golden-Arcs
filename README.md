 <div align="center">

  <img src="./assest/Banner.png" alt="Golden Arcs banner" width="100%">

  *A short, atmospheric detective investigation set inside an old manor on a frozen winter night.*

</div>

---

<div align="center">

  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![SVG](https://img.shields.io/badge/SVG-FFB13B?style=for-the-badge&logo=svg&logoColor=black)
  ![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
  ![Playable](https://img.shields.io/badge/Status-Playable-success?style=for-the-badge)

</div>

---

## 📖 About

**Golden Arcs** is a browser-based detective mystery game inspired by classic murder mysteries and Gothic manor stories.

Lady Harriet Arc is found dead behind a locked study door. The household insists it was a natural death, but the evidence suggests otherwise.

You step into the role of **Inspector Hale**, arriving at the manor with a case file, limited time, and four people to investigate:

- **Mr. Pemberton** — The long-serving butler.
- **Nell** — The nervous housemaid.
- **Tobias Reed** — The head gardener.
- **Chef Marco** — The guarded head chef.

Explore the manor, collect physical clues, question suspects, hide in rooms, and catch someone moving evidence.

But be careful. One wrong accusation can cost you valuable progress. **Three incorrect accusations end the case.**

The entire game runs from a single `index.html` file, without requiring a game engine or external JavaScript framework.

---

## ✨ Features

- **Interactive Manor:** Explore a cutaway view of the study, library, kitchen, greenhouse, bedrooms, attic, basement, and other locations.
- **Clickable Evidence:** Search desks, fireplaces, cupboards, pots, mats, beds, and other interactive objects.
- **Four Investigation Phases:** Investigate during Morning, Afternoon, Evening, and Night.
- **Action-Based Time System:** Each phase provides five actions for searching, questioning, hiding, or waiting.
- **Hide-and-Watch Mechanics:** Hide in selected rooms and observe suspects moving evidence.
- **Character Interviews:** Question suspects about the gala, Harriet, the household, and their whereabouts.
- **Detective Notebook:** Review collected evidence, investigation events, suspicion leads, and alibis.
- **Animated Cutscenes:** Custom SVG scenes introduce the mystery and dramatize catches and confession endings.
- **Atmospheric Presentation:** Experience a darker, flickering night theme with period-inspired styling and animated characters.
- **Three-Strike Accusation System:** Build a complete case using evidence and conversations before accusing a suspect.
- **Replayable Investigation:** Evidence movement and timing variations make subsequent investigations different.
- **Responsive Layout:** The interface adapts to desktop and smaller screens.

---

## 🖼️ Screenshots & Gameplay

A look inside the world of **Golden Arcs**, featuring its environments, characters, and interactive investigation mechanics.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Picture 1 — The Manor at Night</strong><br>
      <img src="./assest/atnight.png" alt="The manor at night" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Picture 2 — Exploring the Manor</strong><br>
      <img src="./assest/room.png" alt="Manor room exploration" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Picture 3 — Close-up Investigation</strong><br>
      <img src="./assest/closeup.png" alt="Close-up investigation scene" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Picture 4 — Meet the Suspects</strong><br>
      <img src="./assest/suspectintrog.png" alt="Suspect introduction" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Picture 5 — Character Cutscene</strong><br>
      <img src="./assest/suspectintrogcutscene.png" alt="Suspect introduction cutscene" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Picture 6 — Hiding Animation</strong><br>
      <img src="./assest/hiding%20animation.png" alt="Hiding animation" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Picture 7 — Catching a Suspect</strong><br>
      <img src="./assest/catchingsuspect.png" alt="Catching a suspect moving evidence" width="100%">
    </td>
    <td width="50%"></td>
  </tr>
</table>

---

## 🎮 How to Play

### Run Locally

**Option 1: Open Directly**

1. Clone the repository:

   ```bash
   git clone https://github.com/shivangichaudhary-cse/Golden-Arcs.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Golden-Arcs
   ```

3. Open `index.html` in a modern web browser.

**Option 2: Use a Local Server**

You can also run the project using Python's lightweight HTTP server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### 🌐 Play Online

[**Play Golden Arcs Here**](YOUR_LIVE_WEBSITE_URL)

*Replace the link above with your actual deployment URL.*

### Controls

| Control | Action |
|---|---|
| Mouse Click | Interact with objects and interface buttons |
| Left Arrow | Move to the previous room |
| Right Arrow | Move to the next room |
| Escape / Backspace | Return from a close-up view |
| Rooms Panel | Navigate between rooms |
| Household Panel | Access available suspects |
| Notebook Panel | Review evidence and investigation progress |
| Click Animated Scene | Skip the current cutscene |

### Investigation Loop

1. Read the opening case file.
2. Explore rooms and search interactive objects.
3. Collect important evidence and review it in your notebook.
4. Use the Household panel to interview available suspects.
5. Hide in a room and wait for suspicious activity.
6. Build a complete case against a suspect.
7. Review your evidence and make an accusation.

> **Be careful:** Evidence can be moved or destroyed as the investigation progresses. A clue may not remain where you originally found it.

---

## 🧠 Technical Concepts

### Core Technologies

| Technology | Purpose |
|---|---|
| **HTML5** | Builds the game interface, case file, room layouts, notebook, and overlays. |
| **CSS3** | Handles layout, Gothic-inspired styling, animations, night mode, and responsive design. |
| **JavaScript (ES6+)** | Controls game state, evidence, investigation phases, interviews, verdicts, and endings. |
| **SVG** | Provides the manor, rooms, suspects, animated characters, cutscenes, and interactive artwork. |
| **DOM API** | Dynamically updates interface panels and renders game content. |

### JavaScript Concepts Demonstrated

- Centralized game-state management using a `fresh()` initialization function.
- Data collections using arrays, objects, and `Set`.
- Conditional logic and investigation phase transitions.
- Reusable functions for rendering rooms and interface panels.
- Event listeners for navigation, searching, interviews, and time progression.
- Dynamic HTML and SVG template generation.
- Timers and animation sequences using `setTimeout`.
- Keyboard controls and room navigation.
- Randomized hint timing.
- Replay and reset functionality.
- DOM style and class manipulation.

### UI and Animation Concepts

- Custom SVG artwork instead of relying entirely on external image assets.
- CSS keyframes for blinking, talking, flickering, walking, and cutscene animations.
- Responsive cutaway view of the manor.
- One-point-perspective room scenes.
- Clickable SVG objects.
- Overlay and modal interface states.
- Animated, page-turning detective notebook.
- Dark night theme triggered by the investigation phase.

---

## 🔄 Game Flow

```text
              Opening Cutscene
                     |
                     v
             Case-File Introduction
                     |
                     v
           Enter the Manor and Explore
                     |
                     v
              Collect Evidence
                     |
                     v
              Interview Suspects
                     |
                     v
            Hide and Watch Rooms
                     |
                     v
          Review Clues and Alibis
                     |
                     v
              Advance Time Phase
                     |
                     v
             Build Your Case
                     |
                     v
             Make an Accusation
                     |
              /              \
             v                v
       Case Solved        Case Goes Cold
```

### Evidence and Accusation Logic

Each suspect has an associated set of required clues.

| Suspect | Required Evidence |
|---|---|
| **Tobias Reed** | Half-burned will, mud/boot evidence, cut foxglove stems |
| **Nell** | Tonic bottle, scrap of apron cloth |
| **Mr. Pemberton** | Second set of books, library cabinet key |
| **Chef Marco** | Evidence from the stockpot, hidden bottle of port |

An accusation succeeds only when:

1. Every required clue for the selected suspect has been collected.
2. At least two topics have been discussed with that suspect.
3. The collected evidence and interview information satisfy the game's verdict conditions.

---

## 🗂️ Project Structure

```text
Golden-Arcs/
│
├── index.html          # Complete game implementation
│                       # HTML, CSS, SVG artwork, and JavaScript
│
├── assest/
│   └── Banner.png      # Repository banner
│
├── demo/
│   └── assets/
│       └── img/
│           ├── home.png
│           ├── gameplay.png
│           └── notebook.png
│
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

*Update the folder names above if your actual repository structure differs.*

---

## 🚀 Future Improvements

Some ideas for expanding Golden Arcs:

- Introduce additional suspects and branching motives.
- Add multiple endings and alternate culprits.
- Implement saved investigation progress using `localStorage`.
- Add sound effects and optional ambient music.
- Introduce difficulty modes and clue hints.
- Improve keyboard accessibility and scene navigation.
- Develop a more polished mobile-first touch interface.
- Add tooltips and an interactive onboarding tutorial.
- Refactor the project into a dedicated game engine or modular architecture.
- Add automated tests for evidence collection and verdict logic.
- Experiment with 2.5D-style exploration and environments.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/improve-investigation
   ```

3. Make your changes and test the game in a browser.
4. Commit your changes:

   ```bash
   git commit -m "Improve investigation mechanics"
   ```

5. Open a Pull Request.

Please keep contributions focused and preserve the existing single-page structure unless the project is intentionally being refactored.

---

## 👩‍💻 Author

**Shivangi Chaudhary**

- GitHub: [@shivangichaudhary-cse](https://github.com/shivangichaudhary-cse)

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

Copyright © 2026 Shivangi Chaudhary.
