# mash-home/privacy

Privacy policy for the **mashNet** smart home platform — hosted on GitHub Pages at
[`https://mash-home.github.io/privacy/`](https://mash-home.github.io/privacy/).

Single-file static site: `index.html`.

## Why this repo exists

Apple Beta App Review (TestFlight External) requires a publicly-reachable
privacy policy URL. We host one here as a stop-gap while the marketing site
(`mash-home.com`) does not yet have a `/privacy` route.

## Updating

Edit `index.html`, bump the "Last updated" date, push to `main`. GitHub Pages
redeploys on push (~30s). No build step.

## Cutover plan

When `mash-home.com` ships a real `/privacy` route, point Apple's
App Store Connect → App Information → Privacy Policy URL there and consider
adding a CNAME `privacy.mash-home.com` → this GH Pages site for redundancy.

## Companion

Substantive content in this policy is kept in sync with the
[`PrivacyInfo.xcprivacy`](https://github.com/mash-home/mashNetNexus/blob/main/ios/MashNexus/PrivacyInfo.xcprivacy)
manifest shipped inside the iOS app. If you change one, change the other.
