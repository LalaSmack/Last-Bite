# Last Bite

> **Every bite is a gamble: taste too little and miss the poison, taste too much and risk your own survival.**

**Last Bite** is a 5-day solo game jam game built in Unity. You play as a royal food taster tasked with identifying poisoned dishes before they reach the royal table.
With a limited number of tastes available each round, every decision matters. Carefully investigate the dishes, identify the poisoned foods, and survive the banquet.

🏆 **3rd Place — MGSxBMO Winter Game Jam 2026**

🎮 **[Play Last Bite on itch.io](https://lalasmack.itch.io/last-bite)**

---

## 🎮 Gameplay

As the royal food taster, your job is to determine which dishes have been poisoned.
Each round presents you with a selection of dishes and a limited number of tastes. You must decide which foods to sample and use the information you gather to identify the dangerous dishes.
But tasting comes with a cost.
**Taste too little, and you may miss the poison. Taste too much, and you may put yourself at risk.**

---

## ✨ Features

* 🍴 **Strategic tasting** — Decide which dishes are worth sampling.
* ☠️ **Hidden poisons** — Identify poisoned dishes before they reach the royal table.
* 🎲 **Randomized rounds** — Dish and poison selections vary between rounds.
* ⏳ **Limited tastes** — Manage your available attempts carefully.

---

## 🛠️ Built With

* **Unity 6**
* **C#**

---

## 💻 Technical Highlights

### Data-Driven Food System

Food information is stored using Unity `ScriptableObject`s, allowing individual dishes to maintain their own data such as names and sprites while keeping the gameplay systems separate from the visual assets.

### Dynamic Round Generation

The `RoundSpawner` system handles the creation of each round, including selecting and spawning dishes and managing the gameplay state for the current round.

### UI & Gameplay Feedback

Custom UI scripts handle dish interactions and communicate gameplay information to the player, keeping the tasting system clear and responsive.

### Audio Management

The game uses dedicated audio systems for sound effects and ambient music, including looping background audio and volume transitions.

---

## 🎨 Art & Audio

The game combines original programming and game design with third-party assets.

### Assets

* Food Assets - Free Pixel Food! by Henry Software
* Furniture Assets -Fancy Mansion Furniture Set free by 0_mem0ry
* UI Assets - UI User Interface Pack - Medieval by ToffeeCraft
* Music - Background music from Pixabay Music (Royalty-Free License)
* Sound Effects - Button FX by R. Mocci | Tiny Archive
* Pixel Crosshairs by Donut Studio

All third-party assets are credited and used according to their respective licenses.

---

## 🏆 Game Jam

**5-Day Game Jam**

**Result: 🥉 3rd Place**

This was my first time completing a game within a game jam deadline and publishing a playable build on itch.io.

The project was developed **solo**, including programming, game design, UI implementation, audio integration, testing, asset integration, and deployment.

---

## 📸 Screenshots
<img width="1924" height="1082" alt="Screenshot 2026-02-23 215545" src="https://github.com/user-attachments/assets/87153383-edc2-4fe4-99a5-6355835e345c" />
<img width="1915" height="1055" alt="Screenshot 2026-02-20 103013" src="https://github.com/user-attachments/assets/5d3d5fe5-b573-4de6-8c41-05647b12aadf" />
<img width="1910" height="1055" alt="Screenshot 2026-02-20 163540" src="https://github.com/user-attachments/assets/29fbc966-7287-49a8-9636-b1f029fff8ce" />

---

## 🎮 Controls

| Action           | Input             |
| ---------------- | ----------------- |
| Interact / Taste | Left Mouse Button |
| Navigate         | Mouse             |

---
