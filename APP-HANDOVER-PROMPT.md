# Handover: AI HANDLER BOX
Made: 14/12/2026, 17:43:39

My rules: Android phone only, GitHub website, no computer. Keep replies short.

## Save tokens
1. Read this file first.
2. Do not read or print whole code files. Search the names in the map and open only those lines.
3. No unrelated review or explanation.
4. Keep saved user data working.
5. Return changed files as downloads, not code in chat, with short GitHub update steps.

## Must include
- If this app is built as an APK, keep in-app updates: the app-config.js and capacitor-bridge.js script tags in <head>, and a Settings card #updCard with ids updVer updMsg updBarWrap updBar updCheckBtn updInstallBtn (buttons), updAuto (checkbox), updUrl (input), plus .hidden{display:none !important}. New apps must include it.

## Skills (always follow)
- Reply in as few words as possible. No intro, no recap, no apology.
- Edit in place with small targeted changes. Never rewrite a whole file unless I ask.
- Before returning code, run a syntax check on every file you changed and say it passed in one line.

## Files attached
- index.html (258 KB)
- app-config.js
- build.yml (.github/workflows/build.yml)
- AIBOX-VERSION-LOG.md
- APP-HANDOVER-PROMPT.md

## This is AI Handover Box ITSELF (self-update)
It makes the handovers and publishes and builds all my other apps, so a break here stops everything.
Installed version: 4.0.10 (latest release). Next version: 4.1.0 or higher. Repo: jacksparow25/APP-HANDLER-. Use a higher version.

### How it works
- Send tab: app + task, then howTo() and newText() write the handover (code map, incText() "Must include", skillsText()).
- Files tab: each app is a folder; files are in IndexedDB aibox, deleted ones in aibox_bin.
- GitHub: ghx() calls the API. Pushes go through pushSafe(), where withUpd()/addUpd() add the update card to OTHER APK apps.
- Publish: openPub(), pubRun(), tplFiles(), TPL_BUILD. It copies its own capacitor-bridge.js into new apps.
- Self update: #updCard plus capacitor-bridge.js (not in index.html).

### Two layers, do not mix
- AI box screens and logic.
- What AI box writes into OTHER apps (UPD_CARD, tplFiles, TPL_BUILD, howTo, newText).
If my request could mean either, ask which in one line. Edit only the AI box index.html; other apps have their own index.html.

### Finding code (saves tokens)
There is no code map in this file. Run grep -n "name" index.html for any id or function, then sed -n A,Bp index.html for only those lines. Never open the whole file. Dual view code starts at the comment "Dual view" (DP, dpDraw, dpEdit, dpadd); Files tab is #t-files.

### Building a feature
- Put it in a section inside the matching tab div (#t-send, #t-files, #t-gh, #t-upd, #t-set); pop-ups are dialog elements.
- Reuse $(id), say(), esc(), twice() (confirm delete), LS and the CSS colour variables.
- New saved data: a new aibox_ key, added to backup() and import. Never rename or reformat old keys.
- Keep the two script tags, #updCard ids and .hidden. A new plugin or permission needs a new APK: tell me.
- For a large feature, build it in small steps I can test one by one.

### Before returning
Run node --check on the inline script, check every $(id) exists and no id is repeated, test the new buttons in a headless browser if you can, then return the full index.html.

### Update steps to give me
Share index.html into AI box > GitHub > My repositories > AI box repo > replace index.html > Run workflow (higher version) > Settings > App updates.

### Saved keys in use
aibox_app aibox_apps aibox_bin aibox_dprepos aibox_draft aibox_favs aibox_folders aibox_gh aibox_ghtoken aibox_ghver aibox_hand aibox_incl aibox_lastfold aibox_lastshare aibox_link aibox_mode aibox_pendwf aibox_pins aibox_prompts aibox_pubv aibox_recent aibox_relapp aibox_root aibox_seen aibox_sel aibox_sendto aibox_skills aibox_skillson aibox_sort aibox_src aibox_syncauto aibox_synced aibox_syncmain aibox_theme aibox_v11
