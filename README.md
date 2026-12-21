# SignBridge-AI

A responsive, static project website introducing SignBridge-AI, an Indian Sign Language recognition and sentence generation project. The site uses semantic HTML, custom CSS, vanilla JavaScript, and locally authored SVG artwork. It has no build step or backend requirement.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server. For example, from the repository root you can run `npx serve .` if Node.js is available.

## Deploy with GitHub Pages

1. Push this website repository to GitHub.
2. Open the repository's **Settings** and select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch containing these files and choose `/ (root)` as the folder, then save.
5. Wait for the Pages deployment to finish. GitHub will display the published site URL in the Pages settings.

The site is self-contained and uses relative paths for local files, so it works from a GitHub Pages project URL. It has no external runtime dependencies.

## Add project screenshots

The gallery currently uses designed placeholders and does not reference missing files. To add screenshots, place image files in `assets/` and replace each `.gallery-placeholder` block in `index.html` with an `<img>` element using a relative path such as `assets/recognition-screen.png`. Add meaningful alternative text to each screenshot.

## Files

- `index.html` — page structure and content
- `style.css` — responsive visual design and animations
- `script.js` — mobile navigation, reveal effects, and current copyright year
- `assets/` — local SVG brand and gesture artwork
