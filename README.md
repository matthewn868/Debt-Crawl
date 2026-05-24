# DEBT CRAWL

A browser-based multiplayer casino RPG built entirely in a single HTML file — no frameworks, no backend, no install. Walk the casino floor, hit the tables, and pay off your debt before time runs out.

---

## How to Play

- You start with **$2,000 in the bank** and **$1,000 in debt**
- Each day lasts **90 seconds** — earn enough to meet your quota or face a penalty
- Survive **5 days**, pay off your debt, and win
- Go broke and the loan shark takes your kneecaps

**Controls**
- `WASD` or `Arrow Keys` — move
- `E` — interact with a nearby table
- `ESC` — leave a table
- Mobile: on-screen D-pad and USE button

---

## Games

| Table | Game | How to Win |
|---|---|---|
| Slots | Slot Machine | Match 2 = 1.5x · Match 3 = 4x · Jackpot 💎 = 20x |
|  Roulette | Roulette | Red/Black = 2x · Green = 14x |
|  Blackjack | Blackjack | Beat the dealer · Blackjack pays 1.5x |
|  Dice | Dice Guess | Exact roll = 10x · Off by 1 = 2x |
|  Baccarat | Baccarat | Player/Banker = ~2x · Tie = 8x |

10 tables across the casino floor — including duplicate tables and a High Slots room.

---

## Multiplayer

Up to **4 players** in real-time — no server, no sign-up, no install required.

**How it works:**
- Host clicks **Create Room** and shares the 4-letter code
- Friends open the same HTML file, click **Join Room**, and enter the code
- Works across different devices, browsers, and networks

**Tech behind it:**
- **PeerJS (WebRTC)** — browser-to-browser connections via a free public broker. No dedicated server needed
- **BroadcastChannel API** — instant sync for multiple tabs in the same browser
- Real-time position broadcasting with 150ms throttle
- Host relays player positions to all connected guests

---

## World

- **30×22 tile map** rendered on HTML5 Canvas
- Smooth camera tracking with lerp interpolation
- **Minimap** in the top right corner
- Animated ceiling lights, canvas gradient shading, table glow effects
- Player characters with directional eyes and walking animation

---

## Economy

- **Daily quota** scales up each day: $500 → $750 → $1,125 → ...
- Miss quota → debt increases by 50% of the shortfall
- Meet quota → pay off 20% of remaining debt
- Losses count against your quota progress — not just wins

---

## 🛠️ Technical Highlights

Built as a **single HTML file** with zero dependencies (PeerJS loads from CDN only when multiplayer is used).

- **80+ JavaScript functions** across game logic, rendering, networking, and UI
- **HTML5 Canvas** for all world and character rendering — no DOM elements in the game world
- **requestAnimationFrame** game loop with delta time for smooth 60fps movement
- **Tile-based collision detection** with per-corner AABB checks
- **Canvas slot machine reels** — scrolling strip with eased animation, pixel-perfect symbol snapping
- **Full Blackjack engine** — proper deck, card values, dealer AI (hits to 17), Blackjack detection
- **Full Baccarat engine** — standard drawing rules for player and banker third card
- **CSS custom properties** design system with consistent color tokens throughout
- **Touch support** — D-pad and interact button for mobile browsers

---

## How to Run

1. Download `debt-crawl.html`
2. Open it in any modern browser
3. No server needed — works from your local file system

For multiplayer, both players need internet access for the initial WebRTC handshake via PeerJS.

---

## Built With

- Vanilla JavaScript (ES6+)
- HTML5 Canvas API
- CSS3 with custom properties
- PeerJS 1.5.2 (WebRTC wrapper, CDN)
- BroadcastChannel API
- Google Fonts (Bebas Neue, Share Tech Mono)
