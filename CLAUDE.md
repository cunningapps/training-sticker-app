# Sticker Scenes: notes for Claude

A sticker-reward app for a toddler (age 3) during potty training. After a success, a grown-up awards a sticker; the child picks one and places it in a nature scene.

## The person you're working with
- Not a programmer. Explain what you're doing in plain English, step by step.
- Wants a plan they agree to before anything big gets built.
- On a Claude Pro plan and doesn't want to buy extra usage. Warn them before any unusually expensive step, and don't start subagents.

## Where it runs
- Old iPad running iPadOS 16.6, Safari, added to the Home Screen as a web app.
- Hosted on GitHub Pages at https://cunningapps.github.io/training-sticker-app/ and published from the `main` branch (root folder). Pushing to `main` updates the live app within a minute or two; the iPad picks up the update the next time the app opens online.
- No build step and no dependencies. Plain files: `index.html` (the whole app), `icon.png`, `manifest.json`, `sw.js` (offline cache, network-first).

## How the app works
- Home screen: big picture buttons for Safari, Arctic, Desert, Tropical Island, Jungle, Riga (Freedom Monument, in autumn) and Lake Como, in rows of 3 + 3 + 1 (rows of two in portrait).
- In a scene, a grown-up holds the star (top right). Hold 2s and release: a pick-1-of-3 sticker chooser, drawn from that scene's stickers. Hold 5s and release: the "Clear this scene?" menu.
- Lake Como (`math:true` in `SCENES`) is different: the child taps the star and solves an addition problem, then gets the same chooser. Both numbers are 1-9 and answers go up to `MAX_SUM` (10; set it to 18 for harder sums). A wrong answer just wiggles. Holding 5s still opens the clear menu.
- Stickers can be dragged anywhere, and are saved in localStorage (key `sticker-scenes-v1`) as `{n, x, y}` with x/y as fractions of the screen. Don't change the key or the format, or saved stickers will be lost.
- The house button (top left) goes back to the home screen.

## Design rules (agreed with the user)
- Art style: cute but about 15% less cartoony. Natural colors, soft shading and fine texture (the `VOL` filter), no pink cheeks, small eye highlights, subtle smiles. Toddler-friendly, even for predators.
- No sounds. No words except what an adult needs to work the app.
- Big touch targets for small fingers.
- All art is drawn in code as SVG: stickers in `ART` (100x100 box) and backgrounds in `BG` (1000x750). Both are turned into `<img>` data URLs so they render well on an older iPad. Each sticker must be valid XML (no duplicate attributes), or it shows up blank.
- To add a sticker, add its drawing to `ART` and its name to the scene's `stickers` list in `SCENES`. To add a scene, add a `BG` entry plus a `SCENES` entry with a mascot.

## Before pushing
- Test with the preinstalled Playwright at iPad size (1024x768). Check that every sticker and background image loads, that there are no console errors, and look at screenshots.
- Send the user a preview, and push to `main` only once they're happy (or have asked you to push).
