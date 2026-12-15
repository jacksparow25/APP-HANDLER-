# AI box app: version log (attach this to chats about the AI box app, not the Tank Sounding one)

- 1.2.0: folders are called "apps"; files may have sub-paths (`App/.github/workflows/build.yml`); ZIP upload unpacks in the app; Send tab "Send an app" (ids `asel areq ahtml aprompt`) attaches a generated HOW-TO-READ.md.

- 1.3.0: Send an app has task picker (`TASKS`), handover picker (localStorage `aibox_hand`), per-file ticks (never automatic), preview, token estimate. Key files are never sent.

- 1.4.0: recycle bin in separate IndexedDB `aibox_bin` (30 days); `dbPut` bins any file it overwrites, use `trash()` to delete, `rawPut`/`dbDel` skip the bin. Shared-in files can replace a chosen file.

- 1.5.0: native plugin `FolderIn` (pick, list, read) for Upload folder and auto-load (`aibox_root`, `aibox_synced`). build.yml now sets signingConfig to the repo debug.keystore (earlier builds were signed with changing keys).

- 1.6.0: Files tab lists apps, then files inside one; sort and type filters; `split()` turns an uploaded parent folder into separate apps; Custom button with prompt only / files only / both. No native change.

- 1.7.1: Upload folder button renamed "Upload app folder".

- 1.8.0: side menu (☰ or swipe from the left edge): bookmarks (`aibox_pins`, keys are file names or `app:Name`), handover files (names containing handover or how-to-read), recent files (`aibox_recent`). Pin buttons `vpin` (viewer) and `fpin` (app).

- 1.9.0: GitHub push from the app through the GitHub API (one commit with all folders). Settings keys in `aibox_gh` (repo, branch, prefix, token). Key files (.keystore .jks .pem .key .env) are never pushed. EXCEPTION to the no-network rule: the app now also calls `api.github.com`.

- 2.0.0: Publish & build (`pubd`): creates the repo, pushes, adds missing Android files (build.yml, package.json, capacitor.config.json, app-config.js, capacitor-bridge.js, icon.png), runs the workflow, shows the APK link. The generated build.yml creates `debug.keystore` once and commits it. Keys: `aibox_pubv`.

- 2.1.0: My repositories (`rpd`): list repos, run workflow, replace/add/delete files. Delete and upload use one Git commit.

- 3.0.0: tabs Send | Files | GitHub | Updates | Settings. Settings keeps only repo, branch, folder, token and the token hint. GitHub tab: repos, publish, push, create repository (name box shown only after tapping it), favourites in a collapsed "Explore other repositories". Updates tab and the bell (`aibox_seen`, `aibox_favs`): latest release of every repo. Files tab: loaded files first, ⇅ sort/filter icon, Select all / none, then uploads, then app actions; "GitHub files (live)" and "Differences" boxes (stored apps are linked to repos in `aibox_link`; compared by git blob SHA-1). Viewer: ✏️ edit, toolbar 📋 💾 📤. Shared files: Replace and Save buttons change colour, nothing replaces automatically; option to also update GitHub and run the workflow. Token also mirrored in `aibox_ghtoken`. Upload app folder remembers the area (`aibox_src`) with a 🔄 refresh.

- 4.1.0 (includes the 3.1.x work): Files tab opens the dual view (phone | GitHub) inline (`dpd` is now a section, not a dialog); the old "GitHub files (live)" box is hidden (ids kept). Tap a text file on the GitHub side to edit and save to GitHub (`ged`, `dpEdit`). ＋ on the GitHub pane adds or creates a repository (`dpad`, key `aibox_dprepos`, in backup). Send tab: code file picker `acode`, 📷 `ashot` and 📎 `afadd` add files and tick them. Idea box: ➡ Send tab button, Download is a ZIP with screenshots, deleted ideas and cleared Activity go to the recycle bin. New release = green (`.tagn.g`, `.rel.isnew`, green option in `relapp`). Publish suggests a version higher than the latest GitHub release and refuses an equal or lower one (`pubLatest`, `vcmp`). HOW-TO-READ rules 2 and 6 tell the AI to grep, not read whole files.

- 4.1.0 also: APK download (`dlApk`): if the in-app fetch fails ("Failed to fetch", CORS in the WebView), it retries with the native `CapacitorHttp` plugin (no CORS, follows redirects). Works for public repos. Still falls back to the browser after two failures.

## Rules learned
- Never write the text `</script>` inside a JavaScript string in index.html; write `<\/script>`.
- Toast messages (`say()`) are moved inside the open dialog so they are visible.
- After editing, check that every `$('id')` has a matching `id=` in the HTML.
