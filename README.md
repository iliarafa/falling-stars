# Falling Stars

[Play Falling Stars](https://allmyfallingstars.io/) in a browser. Catch 44 stars to launch into space. On the ground, five consecutive catches restore one lost life. In space, move freely and dodge hazards starting at 75 catches. After each run, play again or make a wish.

Built as a single HTML5 canvas file, wrapped with Capacitor for iOS deployment.

## Play

Open `index.html` in any browser. Use arrow keys, WASD, or drag with a mouse or finger to move. Your best score is saved in the current browser. Desktop runs fit the window up to 16:9. Resizing scales the active game, and the next run adopts the new proportions.

## Late game

- **150 stars · Black Hole** — Steer against the moving gravity well. Its core takes one life and ejects you to the far side.
- **250 stars · Deep Space** — Catch the hollow electrons around Hydrogen, Helium, Lithium, Beryllium, Boron, and Carbon. Each atom uses a simplified shell model. Warm pixels represent protons and cool pixels represent neutrons. Completing a constellation restores one missing life. Each discovery changes the sky. Completing all six reveals a galaxy and a wish prompt. Tap the question to make a wish or go back to your results. Future runs start with a fresh sky and keep your completed chart.
- **Star Chart** — Open it from the results screen or append `#chart` to the game URL. Regular runs save each point in local storage. Practice either level without changing your collection or best score. The practice finale returns to the chart.

## iOS Build

Requires Node.js and Xcode.

```bash
npm install
mkdir -p www && cp -R index.html fonts www/ && npx cap sync ios
npx cap open ios
```

Then build and run from Xcode (Cmd+R).

## Stack

- Vanilla HTML/CSS/JS (no frameworks, no bundler)
- HTML5 Canvas with pixel art sprites
- Capacitor 8 for native iOS wrapper
