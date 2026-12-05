HEX & HEARTH - play it as a home-screen app

Why: Safari on iPhone will not let a web page go fullscreen. A page saved to the
Home Screen opens with no address bar or tab bar, so nothing pops up and down while
you play. For that it has to be opened from a real web address, not a file.

1. Put this folder online (free, about a minute):
   - Netlify Drop: open https://app.netlify.com/drop and drag this whole folder
     (hex-and-hearth-web) onto the page. You get a link like https://something.netlify.app
   - or GitHub Pages: make a repository, upload these files, then turn on Pages
     under Settings > Pages.

2. On the iPhone, open that link in Safari.

3. Tap the Share button (square with an arrow), then "Add to Home Screen", then Add.

4. Play from the new cauldron icon. It runs fullscreen and also works offline
   after the first launch.

Android / Chrome: open the link, then use the menu > "Install app" (or "Add to Home
screen"). The in-game fullscreen button also works in the browser.

Notes
- The home-screen app keeps its own saves, separate from Safari's. A run started
  in Safari will not appear in the app, and the other way round.
- To update: upload the new index.html (and sw.js) over the old ones. The app picks
  up the new version the next time it is opened with a connection.
