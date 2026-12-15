# mum_app

## Mummy's Christmas Game Show

A no-build, static Christmas quiz game. `index.html` is the complete app, so it can be served directly by GitHub Pages.

## Run locally

From this directory, run `python3 -m http.server 8000` and open `http://localhost:8000` in a modern browser. Choose **This is the TV** to play. The game also includes a phone-sized remote view.

The remote uses the browser's `BroadcastChannel` API, which syncs tabs and windows in the same browser on the same device. GitHub Pages is static hosting and does not provide cross-device realtime messaging; use the on-screen TV controls, or connect a realtime service if you need a separate phone and TV to communicate.

## Publish with GitHub Pages

1. Create a GitHub repository named `mummys-christmas-game-show`.
2. From this project directory, commit and push the files:

   ```sh
   git add index.html README.md
   git commit -m "Add Christmas game show"
   git remote add origin https://github.com/YOUR-USERNAME/mummys-christmas-game-show.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. GitHub Pages will show the published URL in the same settings page after its first deployment.

No package installation, build step, or secrets are required.

## Game details

The five-question quiz gives Mummy a new clue whether an answer is right, wrong, or timed out. The destination guess, putting challenge, unwrapping moment, and boarding-pass reveal lead to Albania, 3–6 June 2027, at Crowne Plaza Durrës.
