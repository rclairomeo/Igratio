# Igratio

A Chrome bookmarklet that shows who doesn't follow you back on Instagram.

## Install

1. Open `index.html` in Chrome.
2. Show the bookmarks bar (`Ctrl` + `Shift` + `B`).
3. Drag the **Igratio** button onto the bookmarks bar.

## Use

Go to instagram.com while logged in and click the **Igratio** bookmark. A panel loads your followers and following lists and has these tabs:

- **Not following back**: accounts you follow that don't follow you.
- **Changes**: what's different in "Not following back" since your last check.
- **Unfollowed you**: people who followed you at your last check and don't now.
- **New followers**: people who started following you since your last check.
- **Whitelist**: accounts you've hidden from "Not following back".

It's read-only and runs entirely in your logged-in Instagram tab. Your password isn't used, and nothing is sent anywhere else. The whitelist and history are saved in your browser's local storage for instagram.com.

The bookmarklet uses Instagram's internal web API, so it may stop working if Instagram changes its site.
