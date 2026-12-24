SHUGYŌ 100 — iPhone Home Screen web app

WHAT IT DOES
- Tracks 10 press-ups per calendar day for 100 consecutive days.
- One check-in per day, automatically date/time stamped.
- A missed calendar day resets the active streak; the next check-in becomes Day 1.
- Keeps check-in history and best streak in this browser on this device.
- Shows a 100-day completion message.

IMPORTANT LIMITATIONS
- This is a web app, not an App Store app.
- Data is stored in Safari's local storage on this iPhone. Do not clear Safari website data or delete the site if you want to keep the history. It does not sync to other devices.
- iOS web apps cannot reliably schedule a conditional 9pm local notification without a push-notification server. This version therefore does not claim to send a 9pm reminder while closed. You can set a daily 9pm reminder in the iPhone Reminders app as a workaround; dismiss it when you have checked in.

HOW TO PUT IT ON YOUR IPHONE
1. The files must be hosted at an HTTPS website. A practical free option is GitHub Pages.
2. Upload index.html, manifest.webmanifest, sw.js, icon-192.png and icon-512.png to the root of a GitHub repository.
3. In the repository, open Settings → Pages and publish from the main branch/root. Wait for GitHub to provide the HTTPS website address.
4. On your iPhone, open that address in Safari.
5. Tap Share → Add to Home Screen → Add.
6. Launch SHUGYŌ 100 from the new Home Screen icon.

The app works offline after it has been loaded once, subject to normal iOS storage behaviour.
