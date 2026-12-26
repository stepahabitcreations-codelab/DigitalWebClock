# DigitalWebClock
DigitalWebClock is a Single-file HTML Desk Clock app pairing a 60% local photo slideshow (10s fade) with a 40% live 24-hour clock and date. Includes full-screen/iPad Safari home-screen guidance and a dark-red Night Dim mode (25% photo brightness). Runs offline with no dependencies.


Desk Clock

A single-file, zero-dependency HTML web app that turns a tablet, monitor, or browser window into a minimalist digital desk clock paired with a local photo slideshow.

Features
1. Split-Screen Layout: 60% left photo panel and 40% right clock panel on a black background.
2. Local Photo Slideshow: Select multiple local image files (image/*) via URL.createObjectURL, cycling every 10 seconds with a 0.7s opacity transition and revoking previous object URLs when replaced.
3. Live Clock & Date: Polls every second and displays 24-hour HH:MM time in tabular numerals alongside Weekday, Mon D, YYYY.
4. Full-Screen Toggle: Uses Fullscreen API with webkit fallbacks, and displays an alert guiding iPad Safari users to Share > Add to Home Screen.
5. Night Dim Mode: Switches the clock text to dark red (#7a1c1c / #4d1212) and dims the photo panel to brightness(0.25), toggling the button label between Night Dim and Day Mode.

Usage
1. Open index.html in a modern browser (or launch it from a local static server).
2. Click Select Photos and choose one or more image files to start the slideshow.
3. Click Full Screen to enter/exit full-screen view (or add to Home Screen on iPad Safari).
4. Click Night Dim to reduce glare in low-light rooms.

Browser & Platform Notes
1. Includes apple-mobile-web-app-capable, apple-mobile-web-app-status-bar-style, and apple-mobile-web-app-title meta tags plus -webkit- CSS/JS fallbacks.
2. Photos stay local in memory via object URLs and are not uploaded; selecting new photos replaces the active set.
3. No build step, package manager, or external assets are required.
