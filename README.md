# twoplayerchess-website

Production static site for [twoplayerchess.com](https://twoplayerchess.com), served via GitHub Pages (`master` branch, `.nojekyll`, `CNAME`).

Two Player Chess is a digital chess board app for tablet and mobile that works great for two people sitting opposite each other - like a traditional game of chess. One person can also play vs the in-built AI which has multiple personalities/strengths, and you can get tips from the AI for best moves in review mode after the game.

- [Two Player Chess for iPhone and iPad](https://apps.apple.com/app/two-player-chess-2p-chess/id1523171222) (Apple App ID: `1523171222`, Bundle ID: `com.twoplayerchess.game`)
- [Two Player Chess for Android](https://play.google.com/store/apps/details?id=com.twoplayerchess.game)

---

## iOS Promotional Offer Endpoint (`/app-config/ios-offer-v1.json`)

The iOS app checks `https://twoplayerchess.com/app-config/ios-offer-v1.json` anonymously on launch and foreground activation to see whether an App Store Offer Code promotion (e.g. `$9.99` instead of `$14.99` on `com.twoplayerchess.fullversion`) is currently active.

- **File:** `app-config/ios-offer-v1.json`
- **Default / Pre-Launch State:** `"active": false` (keep `"active": false` until the Custom Offer Code is created and active in App Store Connect).
- **Turn ON:**
  - From the sibling `twoplayerchess` repo:
    ```sh
    python3 StoreAssets/offer-config/set_ios_offer.py --on --code LAUNCH999 --push
    ```
  - Or edit `app-config/ios-offer-v1.json` directly (locally or on GitHub.com), set `"active": true`, ensure `"code"` and `"redeemURL"` (`https://apps.apple.com/redeem?ctx=offercodes&id=1523171222&code=<CODE>`) match your App Store Connect Custom Offer Code, and commit to `master`.
- **Turn OFF:**
  - Run `python3 StoreAssets/offer-config/set_ios_offer.py --off --push` from `twoplayerchess`, or set `"active": false` in `app-config/ios-offer-v1.json` and commit to `master`.
- **CDN Propagation:** GitHub Pages serves static files with `Cache-Control: max-age=600`, so changes go live globally within **1–10 minutes** of pushing to `master`.
- **Full Documentation:** See `StoreAssets/offer-config/README.md` in the `twoplayerchess` monorepo.
