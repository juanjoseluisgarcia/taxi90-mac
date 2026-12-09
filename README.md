# Taxi90 para Mac

The download page and Sparkle update feed for the Taxi90 Mac app, served by GitHub Pages:
<https://juanjoseluisgarcia.github.io/taxi90-mac/>

- `index.html`, `en.html`: the page (Spanish, English).
- `download.html`: redirects to the newest DMG. Written by the release script.
- `releases/`: the notarised DMGs, their release notes and `appcast.xml`, which installed copies
  check for updates. Every update is signed with the Taxi90 Sparkle key.

Don't edit `releases/` or `download.html` by hand: `apps/apple/Scripts/release-mac.sh` in the
app's repository builds a release, adds it to the feed and (with `--publish`) pushes here.
