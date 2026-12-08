# Divine Flower — First Prototype

A mobile-first, browser-playable first-person prototype for Ko's story, built to be tested in iPhone Safari.

## Play locally / on GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Once GitHub Pages finishes publishing, open the Pages URL on your iPhone.

## Current prototype
- Touch joystick for movement.
- Drag on the right side of the screen to look around.
- Shoot button and simple practice targets.
- Health and stamina HUD.
- Return Anchor: set an anchor, then return to it while within 6 metres.

## Important design note
The 6-metre initial Return Anchor limit is part of the established game design. The 3-second cooldown in this prototype is only a temporary gameplay placeholder, not a confirmed story/game rule. Health, stamina drain, target placement, and the training yard are also prototype values/content for testing.

## Technical notes
- Runs as a web game using Three.js from a CDN.
- No build tools or computer required to edit the initial files in GitHub's web interface.
- Internet access is required to load the Three.js module.
- This is a small mechanics test, not yet the full Saint Lauren open world.
