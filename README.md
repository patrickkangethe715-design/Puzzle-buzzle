# Puzzle Buzzle v3 — 20-level prototype

## Included
- Responsive 3D sliding-number puzzle for touch and mouse
- 20 levels: levels 1–5 use 3×3; levels 6–20 use 4×4
- Level selection; next level unlocks after a win
- Coins, moves, timer, hint and sound toggle
- Saves current level, unlocked level, coins and sound setting in browser local storage
- PWA manifest, app icon and service-worker shell cache

## Android phone quick test
1. Extract the ZIP using Files by Google or your phone's file manager.
2. Upload all five files to a static HTTPS host. Keep index.html, manifest.json, sw.js and icon.svg together in the same folder.
3. Open the HTTPS link in Chrome. Tap Play level, move tiles and test the level menu.
4. Chrome menu → Install app / Add to Home screen (the exact label can vary).

Three.js is loaded from jsDelivr CDN. The first run requires internet, and 3D engine assets are not cached for fully offline operation. This is a prototype and must be device-tested before commercial release.

## Android-native store release
A Play Store app requires a native Android wrapper/build and signed Android App Bundle (.aab), plus store listing, privacy/data safety details, content rating and policy compliance. This ZIP is a web app, not an AAB. A cloud build can be configured from a phone, but it needs accounts and testing.

## Play testing
For some new personal developer accounts, Google requires a closed test with at least 12 opted-in testers for 14 continuous days before production access. Check your own Play Console account's dashboard for the exact applicable requirement.

## Monetization
KSh 500 is a target retail price, not guaranteed net earnings. The store sets available local price tiers and deducts its service fee/taxes. For a downloadable game, check the storefront's Kenya payout support and payment method before relying on it.
Puzzle Buzzle deployment update
