# Ludo Server

Online Ludo game: a Node.js WebSocket server plus a browser client (installable PWA). This is a team project, built by Ahmed Mohamed Abdelaziz together with a friend.

## What it does
- Play Ludo in the browser, offline against the computer or online against real players.
- Online: private rooms with a code to share with friends, or quick match in these modes: 1v1, 2v2 (teams), 4-player free for all, or any.
- The server is authoritative: clients only send intents (roll, move) and the room validates them with the game engine.
- Accounts: username and password, email, or Google sign-in, or play as a guest. Friends list, friend requests, invites, block list, leaderboard, rating with tiers, XP and levels, profile pictures.
- In-game voice chat between players (WebRTC, where the browser supports it).
- Arabic and English interface, dark and light themes, 3D or flat board, sound effects.
- Works offline after the first load (service worker).

## Run it locally
Requires Node.js 18 or newer.
```
npm install
npm start
```
The server listens on `PORT` (default `8080`) and serves the web client from the same folder. Open `http://localhost:8080`. A health check is at `/health`.

By default the client in `config.js` connects to a hosted server. To use your own, change the address there:
```js
window.LUDO_CONFIG = { server: "ws://localhost:8080" };
```

## Files
- `server.js` HTTP and WebSocket server, accounts, friends, matchmaking, leaderboard
- `room.js` room logic shared by the server and the offline computer mode
- `engine.js` Ludo rules
- `index.html`, `app.js`, `style.css`, `sw.js` browser client and service worker
- `render.yaml` deployment blueprint for Render (free web service)

## Configuration (environment variables, all optional)
- `PORT`, `TURN_SEC` (turn timer), `BOT_MS`, `QSTART_SEC`, `GRACE_SEC`
- `DATA_FILE` where accounts are stored (default: a file in the system temp folder)
- `SESSION_SECRET` key used to sign sessions. Set it in production, otherwise a random key is generated on each start.
- `GOOGLE_CLIENT_ID` for Google sign-in
- `UPSTASH_URL`, `UPSTASH_TOKEN`, `UPSTASH_HASH` to keep accounts in Upstash Redis
- `TURN_URLS`, `TURN_USER`, `TURN_CRED` to add a TURN server for voice chat (WebRTC ICE)
- `REWARDS_URL`, `LUDO_SECRET` enable an optional rewards link. Off unless both are set.

No secrets are stored in this repository. Set them as environment variables on your host.

## License
MIT, see [LICENSE](LICENSE).
