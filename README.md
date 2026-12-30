# Sayso

Truth or Dare for friends, families and couples. Works on phones straight from the browser, installs like an app, and needs **no server of your own**.

## How it works

- **GitHub Pages** hosts the files (free).
- Phones connect **directly to each other** (WebRTC, via the bundled PeerJS library). The host's phone runs the game and every other phone follows it.
- The free public PeerJS matchmaking service is used only to introduce the phones to each other at the start. It does not see or store the game.

## Put it online (5 minutes)

1. Create a new repository on GitHub (for example `sayso`), set to **Public**.
2. Upload every file from this folder to the repository (drag and drop works). Keep them in the top level, not inside a sub-folder.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick **main** and **/ (root)**, then Save.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/sayso/`.

## Test with friends

1. Everyone opens the link on their phone.
2. One person picks a category, enters their name and taps **Create room**. Share the invite link or the 5-letter room code.
3. Friends open the invite link (or tap **Join with a room code**), then the host taps **Start game**.
4. Install it: in Chrome (Android) tap the menu then **Add to Home screen** or **Install app**. On iPhone use Safari, tap Share, then **Add to Home Screen**.

Pass phone mode (several people on one phone) and Solo mode work offline once the app has loaded.

## Make an Android app file (optional)

Go to https://www.pwabuilder.com, paste your GitHub Pages link, and follow the Android steps to get an APK you can send to testers. Send iPhone users the web link instead.

## Game rules in this build

- Each player has 3 skips. A skip costs 20 points. With two players the points go to the other player, with more players half goes to the judge and half is spent.
- Everyone starts with 100 test points. Finishing a task earns 10. The "Add 20 test pts" button on the wheel screen is for testing only.
- **18+ Spicy** is for consenting adult couples and lovers. Passing is always free and unlimited there. Content is suggestive and playful, not explicit.
- Players can add their own tasks from the home screen or lobby.
- The age check is a simple confirmation, not real verification.

## Known limits of this test build

- Some mobile networks block direct phone-to-phone connections. If a friend cannot join, try the same Wi-Fi or one person's hotspot. A relay server would fix this later.
- If the host leaves, the game ends. There is no reconnect yet.
- Custom tasks are not moderated and are not filtered.
- No ads, purchases, accounts or chat yet.
- The name "Sayso" is already used by other apps. Check the app stores, domain and trademark registry before a public launch.

## Files

`index.html` the whole app · `peerjs.min.js` connection library (PeerJS 1.5.4) · `manifest.webmanifest`, `sw.js`, icons: make it installable · `.nojekyll`: tells GitHub Pages to serve files as they are.
