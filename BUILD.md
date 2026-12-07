# Gopass Bridge – test build of PR #353

This branch contains only the unpacked Chrome extension, assembled like `make develop`:
`manifests/chrome-manifest-dev.json` → `manifest.json` plus `web-extension/*`.

- Source: branch `pr353-username-first` = upstream PR gopasspw/gopassbridge#353, commit 5036011
  ("Fill username on username-first login pages"), unchanged.
- Extension ID (fixed by the dev manifest key): `nmlipgjeejicjaapphmmonmlfkecmnoi`

## Install
1. `git clone -b pr353-chrome-build https://github.com/ChristianGeng/gopassbridge ~/opt/gopassbridge-pr353`
2. `chrome://extensions` → Developer mode → disable the Web Store Gopass Bridge → Load unpacked → pick that folder
3. Add `chrome-extension://nmlipgjeejicjaapphmmonmlfkecmnoi/` to `allowed_origins` in
   `~/.config/google-chrome/NativeMessagingHosts/com.justwatch.gopass.json`, restart Chrome
