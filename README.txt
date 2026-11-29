TURNFIGHT DOJO — FIREBASE MULTIPLAYER SETUP
===========================================

Files
-----
- Turnfight Dojo.html: the game, with Firebase room creation/joining, simultaneous turn submission, reconnection and rematches.
- firebase.database.rules.json: Realtime Database security rules. Publish these before testing.

1. Create a Firebase project
----------------------------
1. Open https://console.firebase.google.com/ and create a project.
2. In Project settings > General, add a Web app. Register the app and copy its Firebase configuration.
3. In Authentication > Sign-in method, enable Anonymous authentication.
4. In Realtime Database, create a database. Choose a region close to most players. Copy its database URL.
5. In Realtime Database > Rules, replace the rules with the contents of firebase.database.rules.json and publish.
6. In Authentication > Settings > Authorized domains, make sure your GitHub Pages domain is listed (for example, YOURNAME.github.io).

2. Add the Firebase configuration to the game
---------------------------------------------
Open Turnfight Dojo.html in a text editor and find:

  const FIREBASE_CONFIG = {

Replace the placeholder values with the values from your Firebase Web app configuration. Include the exact databaseURL shown by the Realtime Database console. It will usually look like:

  https://YOUR-DATABASE-NAME-default-rtdb.europe-west1.firebasedatabase.app

Do not publish your service-account credentials or private keys. The normal Firebase Web config is designed to be used in browser apps; the database rules are what protect the room data.

3. Publish with GitHub Pages
----------------------------
1. Create a GitHub repository.
2. Put Turnfight Dojo.html in the repository and rename it to index.html.
3. Put firebase.database.rules.json and this README somewhere convenient in the repository (they are setup files, not needed by the game at runtime).
4. In the repository, open Settings > Pages.
5. Choose Deploy from a branch, select the main branch and the root folder, then save.
6. Open the GitHub Pages URL after deployment.

4. Test multiplayer
-------------------
1. Open the game in two separate browsers or devices. Use two different browser profiles if testing on one computer.
2. On the first device, choose Online multiplayer > Create room.
3. Share the six-character room code with the second player.
4. On the second device, choose Online multiplayer, enter the code and select Join room.
5. The host chooses the arena and fighting style, then presses Start fight.
6. Each player plans their move and presses Submit move. The turn begins once both players have submitted.

Reconnection
------------
Firebase Authentication keeps the anonymous player identity in that browser. Realtime Database listeners reconnect automatically, the room code is saved locally, and the latest completed-turn snapshot is stored by the host. Reloading the page in the same browser can rejoin the same room and restore the latest completed turn. A player who closes the tab can reconnect from that browser; clearing browser site data or switching browsers creates a new anonymous identity.

Important prototype limitation
------------------------------
This is a client-simulated prototype: both browsers run the same deterministic game simulation after receiving both submitted orders. Firebase rules prevent one player from writing the other player's submitted order, and the host writes recovery snapshots. This is suitable for private playtesting, but it is not a fully server-authoritative anti-cheat design. A public competitive release should move the authoritative simulation and validation into trusted server code (for example, Cloud Functions or Cloud Run) and add room expiry/rate limits.
