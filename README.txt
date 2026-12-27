QURAN READER — DEVELOPED BY SEMA 

WHAT THIS IS
This is an installable Progressive Web App (PWA), not a native Windows .exe or Android .apk.
It can be installed from a supported browser after it is hosted on an HTTPS website.

FILES
- index.html: app interface
- app.js: Quran reader functionality
- manifest.json: app installation metadata
- sw.js: app-shell caching / service worker
- icon.png and icon-512.png: app icons
- README.txt: this guide

HOSTING
1. Extract this ZIP.
2. Upload the CONTENTS of the Sema-Quran-PWA-Ready folder to the root of an HTTPS static website.
   Keep all filenames together and unchanged.
3. Open the HTTPS website while connected to the internet.
4. Wait for the Quran list and first Surah to load.
5. To use offline, open each Surah while online and press "Save Surah offline".
   This saves that Surah's Arabic/English text (when first loaded) and Arabic audio.
6. Test by turning off internet and reopening the installed app.

INSTALL
Windows 10/11:
- Open the HTTPS app URL in Microsoft Edge or Chrome.
- Use the browser's Install app option (usually in the address bar or browser menu).

Android:
- Open the HTTPS app URL in Chrome.
- Use the browser menu > Install app or Add to Home screen.

iPhone/iPad:
- Open the HTTPS app URL in Safari.
- Tap Share > Add to Home Screen.

OFFLINE NOTES
- The first launch requires internet.
- Each Surah must be loaded and its audio saved while online before it is fully available offline.
- English speech uses the device's speech-synthesis voice; offline availability depends on the device's installed voices.
- Browser/OS storage cleanup can remove saved data. Do not treat this as the only copy of important material.

NATIVE INSTALLERS
For a Windows .exe or Android .apk, this web app must be wrapped/built separately after it is hosted.
An iPhone native .ipa requires Apple's developer/signing and distribution process. The PWA route avoids that for ordinary home-screen installation.

CONTENT / SERVICE
The app fetches Quran text and audio from third-party services. Review their current terms and verify content/audio attribution before public distribution.
This is a starter project. Test on your own devices before relying on offline use.
