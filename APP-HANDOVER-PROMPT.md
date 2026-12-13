# HANDOVER PROMPT: AI Handover Box (Android app with in-app updates)

> HOW TO USE: New chat > attach this file + my current `index.html` (GitHub repo > index.html > Download raw file) > tell me the feature.
> Claude: read this fully. The app is already built and installed. Do NOT re-explain setup. Change the app and give me the short update steps.

## 1. ME / RULES
- Android phone only (Chrome + GitHub website). Give short tap-by-tap steps. No computer, terminal, Android Studio or paid services.
- Give finished files as downloadable files, not long code in chat. Keep replies short.

## 2. WHAT THE APP IS
- Stores my files (handover prompts, index.html of my other apps) and saved prompts, then sends them to any AI app (Claude, ChatGPT, Gemini, Copilot, Perplexity, Grok, DeepSeek, Le Chat) via the phone share list, or opens the AI app with the prompt copied.
- ONE self-contained offline file `index.html` (~25 KB): vanilla JS + CSS, no framework, no CDN, no service worker.
- Bottom tabs: Send (`#t-send`), Files (`#t-files`), Settings (`#t-set`). Pop-up = native `<dialog id="viewer">`.
- Features: file store with search, tick-to-send, viewer (text/image preview, share, save, copy text, rename, replace, delete), saved prompts that remember ticked files, `{request}` placeholder filled from the "Today's request" box, share list send, direct open of AI apps, themes (auto/dark/light + 5 accent colours), backup export/share/import (one JSON file with all files + prompts), in-app updater card.
- Storage: files in IndexedDB db `aibox` store `files` (keyPath `name`, fields name,type,size,added,blob). localStorage keys: `aibox_prompts` (array of {title,text,files}), `aibox_draft`, `aibox_sel`, `aibox_theme` ({mode,acc}), `aibox_app`, `aibox_mode`, `tankcalc_update_url`, `tankcalc_update_auto`. NEVER rename keys or change formats without a migration. My stored data must survive every update.
- Theme method: CSS variables on `:root` (`--bg --card --ink --dim --line --acc --accink --ok --bad --chip`), dark values via `prefers-color-scheme` and `:root[data-theme="dark"]`; accent set inline by `theme()`. New UI must use these variables, never fixed colours. `theme()` also calls `window.nativeTheme(color,dark)` to colour the Android status bar.
- Hooks the Android bridge calls (keep them): `window.appBack()` (return true if it handled Back), `window.appGoSettings()` (open Settings tab).

## 3. ANDROID PACKAGING (already done)
- Capacitor 6 WebView, built free by GitHub Actions. Repo is PUBLIC, files in repo ROOT (flat): `index.html capacitor-bridge.js app-config.js capacitor.config.json package.json icon.png debug.keystore` + `.github/workflows/build.yml`.
- App id `com.aibox.handover`, name "AI Handover Box". Signed with the fixed `debug.keystore` so new APKs install over old ones.
- Workflow "Build app" (manual, inputs version + notes) copies the 3 web files to `www/`, writes version + updateUrl into app-config.js, builds the APK, and publishes a GitHub Release `v<version>` with `AI-Handover-Box.apk`, `bundle.zip`, `version.json`.
- `capacitor-bridge.js` (loaded in `<head>`): blob downloads (`<a download>`) open the Android share sheet; `navigator.share/canShare` with files work; clipboard works; external links open in an in-app browser; Back button closes dialog > `appBack()` > minimise; `nativeOpenApp(pkg)` launches another app by package name (plugin App Launcher); `nativeTheme()`; calls `notifyAppReady()` and cleans old bundles.
- Web rules: standard web APIs only. NOT allowed: File System Access API, service workers, Web Notifications, external scripts/fonts. File input, IndexedDB, localStorage, Blob downloads, canvas are fine. A feature needing a native plugin means a NEW APK (section 6).

## 4. IN-APP UPDATES
Plugin `@capgo/capacitor-updater`, manual mode. Settings > App updates > Check for updates > Download & install. It reads `https://github.com/<my user>/<this repo>/releases/latest/download/version.json` (auto-filled by the workflow), downloads `bundle.zip`, applies, restarts. Data is kept.
- CAN change by update: everything in `index.html`, `capacitor-bridge.js`, `app-config.js`.
- CANNOT (needs new APK): app name, icon, permissions, plugins, `package.json`, `capacitor.config.json`, `build.yml`, `icon.png`.

## 5. YOUR JOB FOR EACH FEATURE REQUEST
1. Edit the attached `index.html`; return the FULL file named exactly `index.html`.
2. KEEP: `<script src="app-config.js">` and `<script src="capacitor-bridge.js">` at the top of `<head>`; the `#updCard` section in Settings with ids `updVer updMsg updBarWrap updBar updCheckBtn updInstallBtn updAuto updUrl`; the `.hidden` CSS class; `window.appBack` / `window.appGoSettings`; the `<dialog>` pop-ups; existing storage formats.
3. Do not touch other files unless truly needed; if you do, name them clearly.
4. Syntax-check the JS (extract the script, `node --check`) before delivering. I cannot debug on a phone.
5. End with exactly these steps (fill the next version: patch +1 for fixes, minor +1 for features; one-line note):
   - GitHub repo > Add file > Upload files > pick `index.html` > Commit changes
   - Actions > Build app > Run workflow > version `X.Y.Z`, notes `...` > Run workflow
   - Wait for the green tick (3 to 8 min)
   - In the app: Settings > App updates > Check for updates > Download & install
Versions must always go up.

## 6. NEW APK NEEDED (rare)
- Name: edit `appName` in `capacitor.config.json` (pencil in GitHub); never change `appId`.
- Icon: upload a new square `icon.png` (same name).
- New plugin/permission: give me edited `package.json` / `build.yml` to paste.
- Then Actions > Run workflow (higher version) > Releases > download `AI-Handover-Box.apk` > install OVER the old app. Never uninstall first (deletes stored files). Remind me to use Settings > Export backup first.

## 7. SECURITY
Public repo: never upload personal files, passwords or keys to it. Stored files stay on the phone. Updates are one-way (GitHub to phone). Turn on two-factor login for GitHub.

## 8. KNOWN BUILD FIXES (inside build.yml, keep)
compileSdk 35 + suppress flag, `work-runtime` pinned to 2.9.1, minSdk 23, `<queries>` in the manifest so the app can see the AI apps. On a failed build ask me for a screenshot of the "What went wrong" lines in the red Build APK step.

## 9. REFERENCE FILES
### app-config.js
```js
// The workflow overwrites version and updateUrl at build time.
window.APP_CONFIG = {
  version: "1.0.0",
  updateUrl: "https://github.com/YOUR-USER/YOUR-REPO/releases/latest/download/version.json"
};
```
### capacitor.config.json
```json
{
  "appId": "com.aibox.handover",
  "appName": "AI Handover Box",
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
  "name": "ai-handover-box",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@capacitor/android": "^6.2.0",
    "@capacitor/app": "^6.0.0",
    "@capacitor/app-launcher": "^6.0.0",
    "@capacitor/browser": "^6.0.0",
    "@capacitor/clipboard": "^6.0.0",
    "@capacitor/core": "^6.2.0",
    "@capacitor/filesystem": "^6.0.0",
    "@capacitor/share": "^6.0.0",
    "@capacitor/status-bar": "^6.0.0",
    "@capgo/capacitor-updater": "^6.0.0"
  },
  "devDependencies": {
    "@capacitor/cli": "^6.2.0"
  }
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
      - name: Icon and AI app visibility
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
          open(f'{res}/values/ic_launcher_background.xml', 'w').write('<?xml version="1.0" encoding="utf-8"?>\n<resources><color name="ic_launcher_background">#0C2A63</color></resources>\n')
          PY
          sed -i 's#</manifest>#<queries><package android:name="com.anthropic.claude" /><package android:name="com.openai.chatgpt" /><package android:name="com.google.android.apps.bard" /><package android:name="com.microsoft.copilot" /><package android:name="ai.perplexity.app.android" /><package android:name="ai.x.grok" /><package android:name="com.deepseek.chat" /><package android:name="ai.mistral.chat" /></queries></manifest>#' android/app/src/main/AndroidManifest.xml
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
          cp android/app/build/outputs/apk/debug/app-debug.apk AI-Handover-Box.apk
      - name: Publish release
        run: gh release create "v$V" AI-Handover-Box.apk bundle.zip version.json --title "v$V" --notes "$NOTES"
```

## 10. START TEMPLATE
"Attached: APP-HANDOVER-PROMPT.md and my current index.html. Follow the handover file. Request: <what you want>. Keep my data working. Return index.html and the update steps."
