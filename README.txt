# Adilesh & Yukta — Editable Wedding Invitation Website

## Preview
Open `index.html` in a modern browser. Keep the `assets` folder beside it.

## Edit the content
Open `index.html` in VS Code, Notepad++, or another text editor and look for `const CONFIG = { ... };`.
- Search for `आदिलेश` / `युक्ता` to edit the couple names.
- Search for `शुभांगी` and `वृषाली` to edit family names.
- Search for `१४ मार्च २०२७` / `१५ मार्च २०२७` (and `start` / `end` ISO dates) to edit event dates and times.
- Search for `maps.app.goo.gl` to replace the Google Maps links.

## Upload and play an MP3 wedding song
Follow these steps to replace the built-in tanpura sound with your own MP3 song:

### Method 1: From your computer (using Git / VS Code)
1. Keep your MP3 file under **25 MB** (recommended under **10 MB** so it loads fast on mobile data). Rename it simply with no spaces, for example `wedding_song.mp3`.
2. Copy the MP3 file into the `assets` folder next to `index.html`:
   `adilesh_yukta_wedding_site/assets/wedding_song.mp3`
3. Open `index.html`, find `musicUrl: ""` inside `CONFIG`, and update it to match your filename:
   ```js
   musicUrl: "assets/wedding_song.mp3",
   ```
4. Save `index.html` and test locally in a browser by clicking the **आवाज बंद / आवाज चालू** button at the top-left.
5. Commit and push the new MP3 and updated `index.html` to GitHub:
   ```bash
   git add assets/wedding_song.mp3 index.html
   git commit -m "Add wedding MP3 song"
   git push
   ```
6. Wait 1–2 minutes for GitHub Pages to rebuild, then open your live site and tap **आवाज बंद** to play the song on loop.

### Method 2: Directly on GitHub website (no commands)
1. Open your GitHub repository: `https://github.com/Pratham1616/Adilesh-Yukta-Wedding-Invitation`
2. Open the `assets` folder, click **Add file -> Upload files**, select your MP3 (e.g. `wedding_song.mp3`, under 25 MB), and click **Commit changes**.
3. Go back to the root of the repository, open `index.html`, and click the **Edit (pencil)** icon.
4. Search for `musicUrl:` and change `musicUrl: ""` to:
   ```js
   musicUrl: "assets/wedding_song.mp3",
   ```
5. Click **Commit changes**. GitHub Pages will redeploy in 1–2 minutes.

*Note: Modern mobile browsers require a tap to start audio, so guests start/pause the MP3 using the top-left **आवाज बंद / आवाज चालू** button.*

## Change the couple photo or opening handshake frames
- Replace `assets/couple_hero.jpg` (keep the same filename) to change the circular portrait on the 1st page.
- Replace `assets/hs_0.jpg` through `assets/hs_5.jpg` to customize the 6 frames of the full-screen opening handshake animation.

## Change colours and typography
At the top of the `<style>` section in `index.html`, edit the CSS variables under `:root`.

## Publish it
Upload the folder contents (`index.html`, `.nojekyll`, and `assets/`) to GitHub Pages, Netlify, or any static host. The `assets` folder must stay next to `index.html`.
