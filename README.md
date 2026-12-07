# ♠ Blackjack Training Simulator

A browser-based Blackjack simulator built for practicing **basic strategy, Hi-Lo card counting, and betting decisions**.

The simulator features a casino-inspired table, animated card dealing, interactive gameplay, a strategy trainer, and a running/true count tracker.

**Play the game:** https://dayumbrook.github.io/Blackjack-Card-Counting-Simulator/

---

## 🎮 Features

- **Blackjack Gameplay**
  - Hit, Stand, Double Down, Split, Surrender, and Insurance
  - Multiple hands with pair splitting
  - Dealer stands on soft 17
  - Blackjack pays 3:2
  - Late surrender and double after split

- **Hi-Lo Card Counting**
  - Automatic running count calculation
  - True count calculation
  - Estimated decks remaining
  - Assisted and Practice modes
  - Hidden count values during Practice mode

- **Basic Strategy Trainer**
  - Hard totals, soft totals, and pairs
  - Strategy chart based on S17, DAS, and late surrender
  - Recommended actions highlighted for your current hand
  - Decision feedback and strategy accuracy review

- **Casino Table Experience**
  - Animated card dealing
  - Win, loss, and push result popups
  - Background lounge-style music
  - Card dealing and result sound effects
  - Adjustable music and sound effect volumes

- **Progress and Settings**
  - Custom starting bankroll
  - 2, 4, 6, or 8-deck shoes
  - Automatic local saving
  - Recent hand history
  - Reset progress and shuffle new shoe

---

## 🃏 Hi-Lo Card Counting System

The simulator uses the standard Hi-Lo counting system.

| Cards | Count Value |
|---|---:|
| 2, 3, 4, 5, 6 | +1 |
| 7, 8, 9 | 0 |
| 10, J, Q, K, A | -1 |

**Running Count (RC):** The cumulative value of all exposed cards.

**True Count (TC):** Running Count divided by the estimated number of decks remaining.

The dealer's hidden hole card is only included in the count once it is revealed.

---

## ⚙️ Game Rules

| Rule | Setting |
|---|---|
| Blackjack payout | 3:2 |
| Dealer | Stands on soft 17 |
| Double down | Any first two cards |
| Double after split | Enabled |
| Pair splitting | Enabled |
| Resplitting | Up to four hands |
| Surrender | Late surrender |
| Insurance | Pays 2:1 |

All gameplay uses virtual chips. No real-money betting is involved.

---

## 🚀 How to Play

1. Open the game using the GitHub Pages link.
2. Set your starting bankroll and preferred number of decks.
3. Select your counting mode:
   - **Assisted Mode:** Running count and true count are visible.
   - **Practice Mode:** Count information is hidden while you play.
4. Place your bet using the virtual chips.
5. Click **Deal Cards** to begin.
6. Make your decisions using the available actions.
7. Review your strategy decisions after each hand.

For audio, click **Enable Sound** first. Browsers require user interaction before playing audio.

---

## 🛠️ Built With

- HTML5
- CSS3
- JavaScript
- Web Audio API
- Browser Local Storage

The simulator is self-contained and does not require a backend, database, or external audio files.

---

## 💾 Run Locally

1. Download or clone this repository.
2. Open the `index.html` file in your browser.
3. Start playing.

Your game progress and settings are saved locally in your browser using Local Storage.

---

## 🌐 Deployment

This project can be hosted for free using **GitHub Pages**.

1. Open the repository's Settings.
2. Navigate to **Pages**.
3. Under Build and deployment, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save your settings.
6. Open the generated GitHub Pages URL.

---

## 📌 Disclaimer

This project is intended for educational and entertainment purposes. It is a personal practice simulator for learning Blackjack strategy and card counting. It does not guarantee success in real-world casino games.
