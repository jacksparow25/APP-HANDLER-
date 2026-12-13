# HANDOVER PROMPT: Tank Sounding Calculator (Android app, in-app updates)

> HOW TO USE: Start a new chat, attach this file AND the current `index.html` (download it from my GitHub repo: open the file > Raw/Download), then tell me the feature you want.
> Claude: read everything below first. I already built and installed this app. Do NOT re-explain setup. Just change the app and tell me the short update steps.

---------------------------------------------------------------------
## 1. WHO / CONSTRAINTS
- I work ONLY from an Android phone (no computer). Chrome + GitHub website. Give short, tap-by-tap steps, no terminal commands.
- Reply with short answers. Give me the finished file(s) as downloadable files, not pasted code in chat.
- Never ask me to use a computer, Android Studio, or paid services.

## 2. WHAT THE APP IS
- Ship tank sounding / ullage / volume calculator, bunkering, daily readings, barge sheet. Fully offline.
- ONE self-contained file: `index.html` (about 9,700 lines, ~1.6 MB). Vanilla JS + CSS, no framework, no build step, no external CDN. Libraries (e.g. pdf.js) are embedded inline. Keep it that way: no `<script src="https://...">`, no web fonts from the internet, no service worker.
- When changing it: edit the uploaded `index.html` in place (targeted edits), keep everything else untouched, and return the FULL file named exactly `index.html`.

### Structure you must respect
- Screens: onboarding sections (`.onb-pg`), `<main id="calcScreen">`, `<main id="settingsScreen" class="hidden">`.
- Settings has tabs via buttons `data-st="daily|bunker|barge|general"`. Every settings card has `data-for="<tab>"` and is shown only on that tab. A new settings card MUST have `class="card"` and `data-for="..."`.
- Pop-ups use native `<dialog>` elements (the Android back button closes the top open `dialog[open]`).
- Utility class `.hidden{display:none !important}`.
- Data is stored in localStorage (keys start with `tankcalc_`, e.g. `tankcalc_theme_v1`, `tankcalc_ship_profile_v1`, `tankcalc_ship_settings_v1`, `tankcalc_reading_history_v1`, `tankcalc_bunkering_history_v1`, `tankcalc_tank_aliases_v1`, `tankcalc_bunker_target_v1`) plus IndexedDB for saved ship files/library. Tank data key: `aristarchos_full_trims_v5`.
- NEVER rename or change the format of existing storage keys without a migration: updates must keep my saved data. New data = new key with a `tankcalc_..._v1` name.
- AI features call Google Gemini directly from the page with the user's own API key typed in the app (stored only on the phone).

### Theme method (colours themselves not important)
- `THEMES` object: id -> `{n, bg, panel, raised, line, text, dim, accent, scheme?}` (`scheme:'light'` for light themes). Special ids: `auto` (follows phone light/dark via `prefers-color-scheme`) and `custom` (one colour picker generates an HSL palette).
- `applyThemeVars(th)` writes CSS variables on `:root`: `--bg --panel --panel-raised --line --text --text-dim --accent` (+ status colours `--good --warn --ls-color --hs-color --fuel-hfo --fuel-do`, light themes override them via `LIGHT_FIX`). Saved in localStorage `tankcalc_theme_v1` as `{id, color}`. The barge sheet iframe is re-themed by `applyBargeTheme()`.
- RULE: all new UI must use these CSS variables (`var(--panel)`, `var(--accent)`, ...) and never hard-coded colours, so every theme works. Fonts: `var(--mono)`, `var(--sans)`.

## 3. HOW IT BECAME AN ANDROID APP (already done, do not redo)
- Wrapper: Capacitor 6 (Android WebView), built in the cloud by GitHub Actions (free), because I have no computer.
- Repo (PUBLIC, must stay public): `github.com/jacksparow25/-SHIP-SOUNDING-CALCULATOR`. All files are in the repo ROOT (flat):
  `index.html`, `capacitor-bridge.js`, `app-config.js`, `capacitor.config.json`, `package.json`, `icon.png`, `debug.keystore`, plus `.github/workflows/build.yml`.
- App id `com.tankcalc.sounding`. Signed with the fixed `debug.keystore` so every new APK installs over the old one without losing data.
- Workflow `Build app` (manual "Run workflow", inputs: version + notes) does: copy 3 web files into `www/`, write version + updateUrl into `www/app-config.js`, `npm install`, `npx cap add android`, make icons from `icon.png`, apply Android fixes, build debug APK, zip `www/` as `bundle.zip`, write `version.json`, publish a GitHub Release `v<version>` with 3 assets: `Tank-Sounding-Calculator.apk`, `bundle.zip`, `version.json`.

### What the injected native bridge does (`capacitor-bridge.js`, loaded in `<head>` of index.html)
Inside the installed app only; in a normal browser it does nothing except show the update card text.
- Downloads: `<a download href=blob:...>.click()` is intercepted and sent to the Android share sheet (save to Drive/Files, send via WhatsApp). So for any export, just use the normal blob + anchor download pattern.
- `navigator.share` / `navigator.canShare` (including files) work via the share sheet.
- `navigator.clipboard.writeText/readText` work natively.
- `http(s)` links and `window.open` open in an in-app browser overlay.
- Android back button: closes open `dialog`, leaves Settings, otherwise minimises the app.
- On start it calls `CapacitorUpdater.notifyAppReady()` and deletes old downloaded versions.
- In-app updater logic (Settings > General > App updates card).
Rules for new features: use standard web APIs only (they run in Android WebView/Chromium). Do NOT use: File System Access API (`showSaveFilePicker`), service workers, `beforeinstallprompt`, Web Notifications, external network resources other than the Gemini API. `<input type="file">`, canvas, IndexedDB, localStorage, Blob downloads are fine. If a feature truly needs a new native plugin, tell me it needs a NEW APK (section 6).

## 4. HOW UPDATES WORK (in-app, no reinstall)
Plugin: `@capgo/capacitor-updater` in manual mode (`autoUpdate:false`). In the app: Settings > General > "App updates" > Check for updates > Download & install. App fetches `version.json` from
`https://github.com/jacksparow25/-SHIP-SOUNDING-CALCULATOR/releases/latest/download/version.json`
(auto-filled by the workflow), compares versions, downloads `bundle.zip`, applies it, restarts. My saved data is kept. It can also auto-check when the app opens (toggle in the card).

`version.json` format: `{"version":"1.0.1","url":".../releases/latest/download/bundle.zip","notes":"short text"}`.

### What an update CAN change
Anything inside `index.html` (screens, logic, features, text, themes, calculations), and `capacitor-bridge.js` / `app-config.js` (they are copied into the bundle too).
### What an update CANNOT change (needs a new APK, see section 6)
App name under the icon, app icon, Android permissions, Capacitor plugins/versions, min Android version, anything in `capacitor.config.json` / `package.json` / `build.yml` / `icon.png`.

## 5. YOUR (CLAUDE'S) JOB FOR EVERY FEATURE UPDATE
1. Edit the attached `index.html` and give it back as a file named exactly `index.html`.
2. KEEP these three things in `index.html` (the update system depends on them):
   a) right after `<meta name="theme-color" ...>` in `<head>`:
      `<script src="app-config.js"></script>`
      `<script src="capacitor-bridge.js"></script>`
   b) the green "App updates" card (`id="updCard"`, `data-for="general"`) with ids `updVer updMsg updBarWrap updBar updCheckBtn updInstallBtn updAuto updUrl`, placed just before `#resetAllCard` in the General tab. Shape:
```html
<div class="card" id="updCard" data-for="general" style="border-color:var(--good);">
  <h2>App updates</h2>
  <div class="ai-note" id="updVer"></div>
  <div class="ai-note" id="updMsg"></div>
  <div id="updBarWrap" class="hidden"><div id="updBar"></div></div>
  <button type="button" class="btn full" id="updCheckBtn">Check for updates</button>
  <button type="button" class="btn full hidden" id="updInstallBtn">Download &amp; install</button>
  <input type="checkbox" id="updAuto"> <input type="text" id="updUrl">   <!-- inside <details> "Update link (advanced)" -->
</div>   <!-- full markup lives in index.html, placed just before #resetAllCard -->
```
   c) don't remove `.hidden` CSS or the `dialog`-based pop-ups.
3. Don't touch `capacitor-bridge.js`, `app-config.js`, workflow or configs unless the change really needs it. If you do change one, give me that file too and say clearly which ones to replace.
4. Syntax-check the JS you changed (e.g. run it through node --check on extracted script blocks) before giving the file. I can't debug on a phone.
5. End your reply with exactly these phone steps, with the next version number filled in (patch +1 for fixes, minor +1 for new features) and a one-line note I can paste:
   - GitHub repo > Add file > Upload files > choose `index.html` > Commit changes (replaces the old one)
   - Actions > Build app > Run workflow > version `X.Y.Z`, notes `...` > Run workflow
   - Wait for green tick (~3 to 8 min)
   - In the app: Settings > General > App updates > Check for updates > Download & install
6. Tell me which version I'm on if I say it; the latest published version is whatever I tell you (first release was 1.0.0). Versions must always go UP.

## 6. WHEN A NEW APK IS NEEDED (rare)
Examples: new app name, new icon, new plugin/permission. Steps to give me:
- App name: edit `appName` in `capacitor.config.json` (pencil icon in GitHub). Do NOT change `appId`.
- Icon: upload a new square `icon.png` (same name) to the repo (replaces it).
- New plugin/permission: you give me the edited `package.json` and/or `build.yml` text to paste.
- Then Actions > Build app > Run workflow with a higher version, open Releases > latest > download `Tank-Sounding-Calculator.apk` and install OVER the old app. Never uninstall first (it deletes saved data). Remind me to Export my ship files before big changes.

## 7. SECURITY RULES
- Repo is public: never put personal files, ship data, passwords or API keys in it.
- The API key is typed inside the app only. Don't hard-code keys.
- Updates are one-way (GitHub to phone). The app never uploads my data during an update.

## 8. KNOWN BUILD FIXES (already inside build.yml, keep them)
- Updater library needs Android compileSdk 35 and a newer `work-runtime`: workflow sets `compileSdkVersion = 35`, adds `android.suppressUnsupportedCompileSdk=35`, and pins `androidx.work:work-runtime` to 2.9.1.
- A Google library needs minSdk 23: workflow sets `minSdkVersion = 23`.
- If a build fails: ask me for the "What went wrong" lines of the red step (Actions > failed run > build > Build APK) as a screenshot.

---------------------------------------------------------------------
## 9. REFERENCE FILES (current content)

### app-config.js (version/url are overwritten by the workflow at build time)
```js
// Edit updateUrl ONCE (or paste it later inside the app: Settings > General > App updates > Update link).
// version.json + bundle.zip are produced by:  npm run release -- 1.0.1
window.APP_CONFIG = {
  version: "1.0.0",
  updateUrl: "https://github.com/YOUR-USER/YOUR-REPO/releases/latest/download/version.json"
};
```

### capacitor.config.json
```json
{
  "appId": "com.tankcalc.sounding",
  "appName": "Tank Sounding Calculator",
  "webDir": "www",
  "backgroundColor": "#0f1417",
  "server": { "androidScheme": "https" },
  "plugins": {
    "CapacitorUpdater": { "autoUpdate": false },
    "StatusBar": { "style": "DARK", "backgroundColor": "#0f1417", "overlaysWebView": false }
  }
}
```

### package.json
```json
{
  "name": "tank-sounding-calculator",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@capacitor/android": "^6.2.0",
    "@capacitor/app": "^6.0.0",
    "@capacitor/browser": "^6.0.0",
    "@capacitor/clipboard": "^6.0.0",
    "@capacitor/core": "^6.2.0",
    "@capacitor/filesystem": "^6.0.0",
    "@capacitor/share": "^6.0.0",
    "@capacitor/status-bar": "^6.0.0",
    "@capgo/capacitor-updater": "^6.0.0"
  },
  "devDependencies": { "@capacitor/cli": "^6.2.0" }
}
```

### .github/workflows/build.yml
```yaml
name: Build app
on:
  workflow_dispatch:
    inputs:
      version:
        description: "Version number, higher each time (1.0.0, 1.0.1 ...)"
        required: true
        default: "1.0.0"
      notes:
        description: "What changed (short)"
        required: false
        default: ""
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      V: ${{ inputs.version }}
      NOTES: ${{ inputs.notes }}
      REPO: ${{ github.repository }}
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Check version
        run: echo "$V" | grep -Eq '^[0-9]+\.[0-9]+\.[0-9]+$'
      - name: Prepare web files
        run: |
          mkdir www
          cp index.html capacitor-bridge.js app-config.js www/
          sed -i "s/version: \"[^\"]*\"/version: \"$V\"/" www/app-config.js
          sed -i "s#updateUrl: \"[^\"]*\"#updateUrl: \"https://github.com/$REPO/releases/latest/download/version.json\"#" www/app-config.js
          cat www/app-config.js
      - name: Install and add Android
        run: |
          npm install
          npx cap add android
      - name: Icon and camera permission
        run: |
          pip install pillow
          python3 - <<'PY'
          from PIL import Image
          import os
          im = Image.open('icon.png').convert('RGBA')
          res = 'android/app/src/main/res'
          for d, (l, f) in {'mdpi':(48,108),'hdpi':(72,162),'xhdpi':(96,216),'xxhdpi':(144,324),'xxxhdpi':(192,432)}.items():
              p = f'{res}/mipmap-{d}'; os.makedirs(p, exist_ok=True)
              ic = im.resize((l, l), Image.LANCZOS)
              ic.save(f'{p}/ic_launcher.png'); ic.save(f'{p}/ic_launcher_round.png')
              c = Image.new('RGBA', (f, f), (0,0,0,0)); s = int(f*0.72)
              c.alpha_composite(im.resize((s, s), Image.LANCZOS), ((f-s)//2, (f-s)//2))
              c.save(f'{p}/ic_launcher_foreground.png')
          open(f'{res}/values/ic_launcher_background.xml', 'w').write('<?xml version="1.0" encoding="utf-8"?>\n<resources><color name="ic_launcher_background">#0F2347</color></resources>\n')
          PY
          sed -i 's#</manifest>#<uses-permission android:name="android.permission.CAMERA" /><uses-feature android:name="android.hardware.camera" android:required="false" /></manifest>#' android/app/src/main/AndroidManifest.xml
      - name: Fix Android 35 library requirement
        run: |
          sed -i 's/compileSdkVersion = 34/compileSdkVersion = 35/' android/variables.gradle
          sed -i 's/minSdkVersion = 22/minSdkVersion = 23/' android/variables.gradle
          echo "android.suppressUnsupportedCompileSdk=35" >> android/gradle.properties
          cat >> android/app/build.gradle <<'EOF'

          configurations.all {
              resolutionStrategy {
                  force 'androidx.work:work-runtime:2.9.1'
              }
          }
          dependencies {
              constraints {
                  implementation('androidx.work:work-runtime') {
                      version { strictly '2.9.1' }
                  }
              }
          }
          EOF
          grep -n "SdkVersion" android/variables.gradle
          tail -n 16 android/app/build.gradle
      - name: Sync
        run: npx cap sync android
      - name: Use fixed signing key (so every APK can update the last one)
        run: |
          mkdir -p ~/.android
          cp debug.keystore ~/.android/debug.keystore
      - name: Build APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug
      - name: Make update files
        run: |
          cd www && zip -qr ../bundle.zip . && cd ..
          node -e "require('fs').writeFileSync('version.json', JSON.stringify({version:process.env.V, url:'https://github.com/'+process.env.REPO+'/releases/latest/download/bundle.zip', notes:process.env.NOTES}, null, 2))"
          cp android/app/build/outputs/apk/debug/app-debug.apk Tank-Sounding-Calculator.apk
      - name: Publish release
        run: gh release create "v$V" Tank-Sounding-Calculator.apk bundle.zip version.json --title "v$V" --notes "$NOTES"
```

---------------------------------------------------------------------
- 1.2.0: folders are called "apps"; files may have sub-paths (`App/.github/workflows/build.yml`); ZIP upload unpacks in the app; Send tab "Send an app" (ids `asel areq ahtml aprompt`) attaches a generated HOW-TO-READ.md.

- 1.3.0: Send an app has task picker (`TASKS`), handover picker (localStorage `aibox_hand`), per-file ticks (never automatic), preview, token estimate. Key files are never sent.

- 1.4.0: recycle bin in separate IndexedDB `aibox_bin` (30 days); `dbPut` bins any file it overwrites, use `trash()` to delete, `rawPut`/`dbDel` skip the bin. Shared-in files can replace a chosen file.

- 1.5.0: native plugin `FolderIn` (pick, list, read) for Upload folder and auto-load (`aibox_root`, `aibox_synced`). build.yml now sets signingConfig to the repo debug.keystore (earlier builds were signed with changing keys).

- 1.6.0: Files tab lists apps, then files inside one; sort and type filters; `split()` turns an uploaded parent folder into separate apps; Custom button with prompt only / files only / both. No native change.

## 10. TEMPLATE TO START A NEW CHAT
"Attached are APP-HANDOVER-PROMPT.md and my current index.html. Follow the handover file. Feature request: <describe it>. Keep my data and themes working, return index.html and the update steps."
