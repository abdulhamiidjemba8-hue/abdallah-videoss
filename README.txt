ABDALLA VIDEOS — OFFLINE CHROME APP

FILES
- index.html: video editor
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- logo.png: temporary AV icon

IMPORTANT
Replace logo.png with your own square PNG logo before publishing.
Keep the filename exactly: logo.png.

PUBLISHING
1. Create a GitHub repository named abdalla-videos.
2. Upload all four files to the repository root (not inside another folder).
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS address in Chrome while online.
8. Wait for the page to load fully, then visit it once more while online so the service worker can cache the app.
9. In Chrome, use menu > Add to Home screen or Install app if shown.
10. Test airplane mode by opening the installed app.

VIDEO SAVING
The web app can download an exported video. Android may show downloaded files in Gallery automatically, but this depends on the phone's media scanner and Android version. If it does not appear, open Files > Downloads and move/copy the video to Movies or use Share/Open with Gallery.
A browser-based app cannot guarantee a second independent copy in both Downloads and Gallery on every Android phone.

CURRENT BUILD LIMITATIONS
This is the first PWA packaging step. Offline caching does not itself add advanced editing features. The current editor still needs a stronger export pipeline with original audio mixing and clip splitting before it should be considered a complete professional editor. Browser codec support and maximum video size vary by device.
