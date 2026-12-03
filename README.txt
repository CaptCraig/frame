PICTURE FRAME — offline iPad display app

FILES (keep together in one folder)
  index.html            the app
  sw.js                 makes it work with no internet
  manifest.webmanifest  app name and icon
  icon-180/192/512.png  Home Screen icon

ONE-TIME SETUP: put the folder on a web site (HTTPS)
  e.g. captcraig.net/frame/  or GitHub Pages (CaptCraig.github.io/frame/)
  iPadOS only installs offline web apps from an https:// address.

INSTALL ON EACH iPAD (needs internet just this once)
  1. Open Safari, go to the address above.
  2. Share button -> Add to Home Screen -> Add.
  3. Open "Frame" from its icon once while online.
  After that it runs with Wi-Fi off. Repeat on any other iPad.

FOR A COUNTER-TOP FRAME
  Settings -> Display & Brightness -> Auto-Lock -> Never
  Settings -> Accessibility -> Guided Access -> On (triple-click to lock in)

UPDATING
  Upload the changed files and change VERSION in sw.js (frame-v1 -> frame-v2).
  Each iPad picks it up the next time it opens Frame while online.

Photos live on each iPad only and are not copied between iPads.
