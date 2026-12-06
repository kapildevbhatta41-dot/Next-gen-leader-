# Next Gen Leader web prototype

## Run locally

In VS Code, open the `web-prototype` folder. Install the **Live Server** extension if needed, then right-click `index.html` and choose **Open with Live Server**.

Open the shown address in a browser. On a phone connected to the same Wi-Fi, replace `localhost` with your computer's local IP address.

## Share online

Upload the **contents** of this folder (not the parent `BachatSamuha_App` folder) to the folder selected in GitHub Pages. The deployed folder must contain `index.html`, `app.js`, `i18n.js`, `styles.css`, `manifest.json`, and `service-worker.js` together. These services provide a normal HTTPS URL. Open it on a phone and use the browser menu's **Add to Home Screen** option to install the PWA.

## GitHub Pages update

After replacing the files, wait for the Pages deployment to finish, then open the site once in a private/incognito window. If the old version still appears on an already-installed PWA, close it completely and reopen it; the updated service worker will remove the old cached version automatically.

The wellbeing conversation is a local, rule-based prototype. It does not call an online AI model or send conversations to a server, so no API key is present in the front-end. It remembers context only while the current chat page is open. Wellbeing check-ins remain on the user's device.

This is a front-end wellbeing prototype. It does not send chat entries to a server and does not provide real medical care or verified professional booking.
