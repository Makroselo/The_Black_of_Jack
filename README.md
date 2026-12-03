# 🃏 The Black of Jack

A classic Windows desktop Blackjack game built with C# and Windows Forms (.NET Framework 4.7.2), featuring bot opponents, multi-seat table play, custom card decks, and casino sound effects.

![Main Menu](docs/images/main-menu.jpg)

---

## ✨ Features

- **Multi-Seat Table & Bot Opponents**: Sit at any of the 3 table seats, play solo, or add/remove AI bots to share the table.
- **Full Blackjack Actions**:
  - **Hit** (`+`) — Draw another card.
  - **Stand** (`-`) — Keep your current hand.
  - **Double** (`2X`) — Double your bet and take one more card.
  - **Split** (`↔`) — Split two matching-value cards into two separate hands.
- **Betting System**: Start with `$100` and adjust your wager before rolling each round.
- **8 Customizable Card Decks**: Switch between 8 distinct card deck themes and backs in the **Customize** menu (saved automatically).
- **Audio Feedback**: Card dealing and shuffling sound effects built in.
- **Built-in Guide**: Quick **How to Play** reference directly from the main menu.

---

## 📸 Screenshots

### Table Setup & Seat Selection
Choose your seat, add or remove bots, and place your bet before starting the round.

![Table Setup](docs/images/table-setup.jpg)

### Active Gameplay
Play against the dealer alongside bots with Hit, Double, Stand, and Split controls.

![Gameplay](docs/images/gameplay.jpg)

### Round Results
Track hand totals in real time and see round outcomes such as dealer busts.

![Dealer Bust](docs/images/dealer-bust.jpg)

### Deck Customization
Pick your favorite card deck style from 8 available designs.

![Customize Decks](docs/images/customize-decks.jpg)

---

## 📥 Download & Play

1. Go to the [**Releases**](https://github.com/Makroselo/The_Black_of_Jack/releases) page.
2. Download `The_Black_of_Jack.exe` from the latest release.
3. Run `The_Black_of_Jack.exe` on Windows (requires **.NET Framework 4.7.2** or later, pre-installed on Windows 10/11).

---

## 🛠️ Building from Source

### Prerequisites
- Windows
- [Visual Studio 2022](https://visualstudio.microsoft.com/) (or MSBuild with `.NET Framework 4.7.2` targeting pack)

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/Makroselo/The_Black_of_Jack.git
   ```
2. Open `The_Black_of_Jack.sln` in Visual Studio.
3. Select **Release** configuration and build (`Ctrl+Shift+B`), or run from CLI:
   ```powershell
   msbuild The_Black_of_Jack.sln /p:Configuration=Release /p:Platform="Any CPU"
   ```
4. The compiled executable will be at:
   `The_Black_of_Jack\bin\Release\The_Black_of_Jack.exe`

---

## 🚀 Releasing a New Version

This repository uses GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)) to automatically build and publish `The_Black_of_Jack.exe` whenever a Git tag is pushed (e.g., `v1.0.0`).

---

## 👤 Author

**Makroselo** — [GitHub](https://github.com/Makroselo)

---

> **Note on AI Usage:** This `README.md` and the GitHub Actions release workflow were created with AI assistance. The game's source code itself was developed by the author with little to no AI involvement.
