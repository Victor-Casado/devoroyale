# DevoRoyale

A browser-based 2D multiplayer battle royale, inspired by ZombsRoyale. Players loot boxes for weapons and items, then fight until one is left.

A four-person team built it in May 2025: Victor Casado (team lead), Will Nzeuton, Daniel Park, and Mark Ma. It ran on a DigitalOcean droplet behind nginx at victorcasado.me. That domain now hosts Victor's portfolio, so the game is offline.

## How it works
- **Server:** Node.js and Express serve the pages, with express-session for logins and SQLite for accounts.
- **Matches:** players join with a room code. A WebSocket server (`ws`) keeps each room's game state separate and caps how many players can join.
- **Client:** Pixi.js renders the game in the browser.

The design doc is [design.pdf](design.pdf), and the team's build log is [devlog.txt](devlog.txt).

## Run it locally
You need Node.js.

```sh
git clone https://github.com/Victor-Casado/devoroyale.git
cd devoroyale
npm install
npm start
```

The web server listens on http://localhost:3000 and the WebSocket server on port 8080. The client still points at the old deployment, so before you play, change line 7 of `app/public/js/game.js` to:

```js
const ws = new WebSocket(`ws://localhost:8080/ws/${roomCode}`);
```

## Credits
ChatGPT generated the team flag and the login-screen background.
