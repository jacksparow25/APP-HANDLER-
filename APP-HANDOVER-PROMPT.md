# Handover: APP-HANDLER-
Made: 20/12/2026, 08:44:41

My rules: Android phone only, GitHub website, no computer. Keep replies short.

## Save tokens
1. Read this file first.
2. Never read or print a whole code file. Use the map, then grep -n and sed -n A,Bp to open only the needed lines.
3. No unrelated review or explanation.
4. Keep saved user data working.
5. Return every changed file COMPLETE, as a download with the same file name, not code in chat. Do this without being asked.
6. Read and edit the file with small targeted changes to save tokens, but the file you return must be the whole updated file, never a patch or snippet. Do not re-read a file after editing; run the syntax check only.

## Output rules
- Work only from the attached files. If one you need is missing, name it and stop. Never guess ids, functions or line numbers.
- Say in one line what you will change, then do it.
- FIRST run sha256sum and wc -c on every attached file and compare with Files attached below (bytes and the first 12 hex of sha256). If a file is missing, differs, is only inside a zip with flattened names, or two files share a name, STOP and say which. Never edit a similar or older copy.
- Before returning, count functions, ids and saved keys in the old and new file; none may be lost. Say the counts in one line.
- Never write "rest unchanged" or "..." in code. Never cut a file off.
- Never rename or remove ids, functions, saved keys or script tags.
- Every new id must exist once in the HTML and be used in the JS. Every function you call must exist.
- Always return the complete updated file (for example index.html) as a download with the same file name. Never return patches, diffs or partial code. Never paste a whole file in chat. If you cannot give a download, say so in one line and stop.
- If you cannot run a syntax check, say "Not run" and check brackets, quotes and backticks by hand.
- End with: the new version number (higher), short GitHub update steps, and a 3-line test list (tap this, see that).

## Must include
- Every app made with AI Handover Box is an APK, so always keep these 3 parts (skip them only for AI Handover Box itself, or if I say this is only a website). 1) In-app updates: the app-config.js and capacitor-bridge.js script tags in <head>, and a Settings card #updCard with ids updVer updMsg updBarWrap updBar updCheckBtn updInstallBtn (buttons), updAuto (checkbox), updUrl (input), plus .hidden{display:none !important}. A new app must include it. AI box supplies capacitor-bridge.js and app-config.js when I publish. 2) Receive announcements: the <script id="aiboxHead"> block. Keep it exactly as it is; never edit, move, rename or remove it. It shows an optional Update available prompt (Update now or Later) only when I announce an update, plus a More apps button inside #updCard. It never blocks the app. 3) Control script: AI Handover Box writes the aiboxHead block for me when I push or publish, so do not invent it and never write your own announcement or update-check code. If a new app has no aiboxHead block, say in one line: Push it with AI box, then Updates > Control center > Add control script. Before returning, check that both script tags, the #updCard ids and the aiboxHead block are all still in index.html.

## Skills (always follow)
- Reply in as few words as possible. No intro, no recap, no apology.
- Make small targeted changes, but always return the complete updated file. Do not rewrite or restyle parts I did not ask to change.
- Before returning code, run a syntax check on every file you changed and say it passed in one line.

## Files attached
- .github/workflows/build.yml (22 KB, 22059 bytes, sha256 a35379814d4b)
- AIBOX-VERSION-LOG.md (4 KB, 4433 bytes, sha256 00a49d59658c)
- FILES-COMPACT-PATCH.md (2 KB, 1921 bytes, sha256 53e5f36ec230)
- app-config.js (1 KB, 201 bytes, sha256 b8bf61d6b232)
- capacitor-bridge.js (11 KB, 11340 bytes, sha256 1098602eccf8)
- capacitor.config.json (1 KB, 323 bytes, sha256 bd2bf7add411)
- icon.png (38 KB, 38620 bytes, sha256 e7baa59fefab)
- index.html (414 KB, 423721 bytes, sha256 84d2fbfb376d)
- package.json (1 KB, 525 bytes, sha256 4a222dd8aeec)

## This is AI Handover Box ITSELF (self-update)
It makes the handovers and publishes and builds all my other apps, so a break here stops everything.
Installed version: 5.1.2. Repo: jacksparow25/APP-HANDLER-. Use a higher version.

### How it works
- Send tab: app + task, then howTo() and newText() write the handover (code map, incText() "Must include", skillsText()).
- Files tab: each app is a folder; files are in IndexedDB aibox, deleted ones in aibox_bin.
- GitHub: ghx() calls the API. Pushes go through pushSafe(), where withUpd()/addUpd() add the update card to OTHER APK apps.
- Publish: openPub(), pubRun(), tplFiles(), TPL_BUILD. It copies its own capacitor-bridge.js into new apps.
- Self update: #updCard plus capacitor-bridge.js (not in index.html).

### Two layers, do not mix
- AI box screens and logic.
- What AI box writes into OTHER apps (UPD_CARD, HEAD_CLIENT and HEAD_TAG, tplFiles, TPL_BUILD, howTo, newText).
If my request could mean either, ask which in one line. Edit only the AI box index.html; other apps have their own index.html.

### Building a feature
- If a new feature can be reused in other apps, wrap its JS in a /*FEAT:id*/ ... /*/FEAT*/ comment pair and add it to FEATS (id, t, d, js, needs). Keep that code small and self-contained.
- Put it in a section inside the matching tab div (#t-send, #t-files, #t-gh, #t-upd, #t-set); pop-ups are dialog elements.
- Reuse $(id), say(), esc(), twice() (confirm delete), LS and the CSS colour variables.
- New saved data: a new aibox_ key, added to backup() and import. Never rename or reformat old keys.
- Keep the two script tags, #updCard ids and .hidden. A new plugin or permission needs a new APK: tell me.
- For a large feature, build it in small steps I can test one by one.

### Before returning
Run node --check on the inline script, check every $(id) exists and no id is repeated, test the new buttons in a headless browser if you can, then return the complete updated index.html as a download. Never patches or partial code.

### Do not touch unless I ask
pushSafe(), withUpd(), addUpd(), pubRun(), ghx(), and the LONG DATA LINE (never print or read it).

### Update steps to give me
Share index.html into AI box > GitHub > My repositories > AI box repo > replace index.html > Run workflow (higher version) > Settings > App updates.

### Saved keys in use
aibox_apkdl aibox_app aibox_apps aibox_askrepo aibox_asrc aibox_asrepo aibox_avtab aibox_bin aibox_boxes aibox_browser aibox_dpair aibox_dprepos aibox_draft aibox_favs aibox_feats aibox_folders aibox_ftouch aibox_gh aibox_ghtoken aibox_ghver aibox_hand aibox_hdhist aibox_hdrepo aibox_ideas aibox_incl aibox_lastfold aibox_lastshare aibox_link aibox_mode aibox_notes aibox_ntrel aibox_pendwf aibox_pins aibox_prompts aibox_pubv aibox_recent aibox_relapp aibox_root aibox_runst aibox_seen aibox_sel aibox_sendto aibox_skills aibox_skillson aibox_sort aibox_src aibox_syncauto aibox_synced aibox_syncmain aibox_theme aibox_touch aibox_usbuild aibox_v11

## Map of index.html (line: names)
215: #t-send
216: "Send an app"
220: #aidea
221: #fbrow
222: #incl
226: #fxlist
227: #fxact
233: #adv
242: #selsum
248: #awrap #afiles
249: #asrcrow
252: #apickbox
253: #askw #askl
256: #anocode
262: #apps
266: #t-files
267: #ix "💡 My apps &amp; update ideas" #ixicons #ixbox
268: #dpd
270: #pairsw
272: #fpanel
273: #dppg
274: #dpL #dpLl
275: #dpR #dpRl
277: #dppa
278: #paL #paLl
279: #paR #paRl
281: #dpopsPA #dqsum
284: #dqnote
285: #dpopsAG #dfbar #dftext
286: #dpsum
290: #dpact
291: #fsync "🔁 Folder sync"
295: #fslist
311: #usync "🔨 Build" #uslist
312: #fact
319: #filesec "Stored files"
322: #files
325: #pxsec "🩹 Apply patches"
330: #fbxsec "🧩 Features box"
332: #fbxlist
335: #gmon "GitHub files (live)"
336: #gmnote
337: #gmlist #gmview #gminfo #gmfiles
338: #gdiff "Differences"
339: #gdbody
341: #t-gh
342: "GitHub "
350: #ghmkbox
352: #avsec
353: #avpA #avalist
354: #avpH
355: #avlist #avpS
357: #asft
359: #aslist
361: #favlist
363: #t-upd #hdsec "📣 Control center"
369: #hdtpl
373: #hdprev
376: #hdhist
380: #hdcatl
384: "Other app updates" #pendbox #wfbox #relbox
385: #t-set
387: #boxnote
388: #boxmode
392: #boxlist
394: "Send an app to"
395: "Appearance" #sw
396: #brsec "Open web links in"
397: #apkdlSec "Default APK download"
399: "Backup, export and import"
405: "Recycle bin "
406: #bin
407: #ghCard "GitHub account"
411: #updCard "App updates"
413: #updBarWrap #updBar
417: #updrel
422: #msg
424: #drawer #dtop
425: #dmenu #dwhere
426: #dpins #dhand
427: #dbot #drec
428: #agd "Add from GitHub " #agl
429: #ghd "Push to GitHub" #ghlist
430: #ghbar #ghbarin
434: #pubd "Publish &amp; build"
436: #publog #pubstat
438: #rpd "My repositories"
439: #rplistv #rpitems
440: #rpview #rpinfo
441: "Run build" #rpstat
442: "Files" #rpnote
444: #rpput #rpputt #rpsrcs
448: #rpdel #rpdelt
449: #rpfiles
451: #gcd "Copy files from GitHub"
452: #gcl
453: #dld "Downloading" #dlbw #dlb #dls
454: #gsd "Sync folder" #gsi
455: #gact #gai
457: #avd
462: #avedbox
466: #avopt
468: #rdd "Delete repository"
471: #ged
476: #cfd "GitHub has a different version" #cfl
477: #dpcd "New repositories"
478: #dpad "Add repository"
479: #ntd #ntsec "🔔 Activity" #ntlist
480: #gkd #gkm
481: #viewer
482: #vm #vbody
489: #fbpk "Add as feature"
490: #inbox #ilist #irepnote
492: #ighnote
499: say()
500: esc()
501: copy()
502: twice()
503: kb()
504: mime()
505: dl()
507: db()
508: tx()
510: bin()
512: binAdd()
514: trash()
515: renderBin()
527: saveSel()
528: show()
532: base()
533: dirOf()
534: leaf()
535: join()
536: clean()
537: folders()
538: addFolder()
540: opts()
541: dirOpts()
542: cur_dir()
545: ofType()
546: srt()
547: renderFiles()
571: isText()
572: openViewer()
579: curRow()
583: moveTo()
592: savePresets()
593: renderPresets()
599: buildPrompt()
616: buildText()
617: needBuild()
618: buildPick() #'+p+'build
621: zipFiles()
622: le()
629: uniq()
630: sendSel()
637: edLoad()
638: edOpen()
639: edUse()
642: buildApps()
644: nat()
645: brMode()
646: openWeb()
649: link()
650: openAI()
659: theme()
662: setT()
665: b64()
666: repoFiles()
670: backup()
671: bname()
680: names()
681: names()
690: unzip()
698: addZip()
705: names()
710: hands()
711: setHand()
712: appFiles()
713: chosen()
715: newestMain()
716: renderApp()
724: size()
731: binTrim()
746: featScript()
747: featJs()
748: featPick()
749: featText()
751: incData()
752: incSave()
753: incOn()
754: incText()
755: incDraw()
763: fxLine()
764: fxFile()
775: fxScan()
776: add()
779: fxFill()
781: fxDraw()
785: fxRule()
786: fxAddOwn()
792: or()
798: isAib()
799: aibShow()
800: aibCheck()
801: selfText()
809: you()
810: howTo()
813: "]*>([^"
814: newText()
815: sendApp()
834: hidePre()
838: fp()
839: jget()
841: SM()
842: SA()
843: load()
844: prune()
851: syncSrc()
852: sync()
853: pickDir()
859: split()
868: openBox()
873: targets()
876: plugin()
877: closeBox()
879: doSave()
882: free()
887: checkShared()
893: pins()
894: isPin()
895: togglePin()
896: recents()
897: rec()
901: pinLabel()
902: fpinLabel()
905: drow()
906: renderDrawer()
914: openDrawer()
925: ghRepo()
926: ghLink()
928: ghApi()
930: ghFiles()
931: ghPath()
933: pushPath()
937: ghRender()
938: ghReset()
939: ghTree()
942: openGh()
944: b64f()
957: LONG DATA LINE (5 KB), never print or read it
958: ghx()
959: wait()
960: plog()
961: slug()
962: pubIcon()
965: wfList()
968: wfDispatch()
969: go()
970: post()
973: hasWf()
974: tplFiles()
977: pubVers()
978: vcmp()
979: pubLatest()
980: bumpVer()
981: selfRepo()
982: knownVer() c()
986: nextVerFor()
987: verSave()
988: pubVerFor()
989: openPub()
990: pubFill()
997: gqRun()
998: tryAgain()
999: commitItems()
1003: HEAD_CLIENT()
1008: ls()
1009: cmp()
1010: el()
1014: openUrl()
1015: ready()
1016: st()
1017: done()
1018: upd()
1026: show()
1036: check()
1042: others()
1043: paintBtn()
1047: loadCat()
1049: grab()
1056: more()
1067: start()
1073: #updCard "App updates" #updBarWrap #updBar
1074: addUpd()
1078: withUpd()
1081: pushSafe()
1082: up()
1084: pubCommit()
1086: pubWatch() poll()
1091: pubRun()
1096: noBuild()
1099: tryRef()
1112: disp()
1117: apkReady()
1118: pubBuild()
1134: encPath()
1135: openRp()
1136: rpLoad()
1138: rpList()
1142: rpOpen()
1148: rpSay()
1149: rpErr()
1150: rpFiles()
1151: rpDelLabel()
1152: rpFileList()
1158: rpDest()
1161: rpPanel()
1165: rpSrcs()
1170: rpUpload()
1198: saveGH()
1201: fmtT()
1202: fmtD()
1203: setLink()
1204: lw()
1205: ghLine()
1206: tabHook()
1213: relOf()
1214: relSeen()
1215: relNew()
1216: relBell()
1217: relMark()
1218: favs()
1219: relScan()
1221: nxt()
1224: relFolderNew()
1225: relRender()
1231: relEnter()
1237: favRender()
1244: updRepo()
1245: updRelEnter()
1264: markBtns()
1269: nextVer()
1270: igRepos()
1271: fill()
1273: syncIgh()
1275: cfResolve()
1279: fin()
1285: inboxGh()
1295: stemOf()
1296: diffApp()
1303: grp()
1305: destFor()
1308: gitSha()
1309: storedList()
1310: repoInfo()
1311: linkOf()
1312: treeOf()
1313: ghPutFiles()
1314: ghGetBlob()
1315: gmEnter()
1317: gmRefresh()
1319: gmRender()
1320: gmOpen()
1324: matchS()
1325: gmFiles()
1335: gdApp() sec()
1336: row()
1344: gdRun()
1350: gaOpen()
1355: gaUpload()
1370: openEdit()
1371: dropFile()
1372: fileBtns()
1374: handFile()
1398: skCustom()
1399: skOn()
1400: skAll()
1401: skillsText()
1402: skRender()
1418: avDb()
1420: avPut()
1421: avLoad()
1422: avName()
1423: avIcon()
1424: avRender()
1426: avEnter()
1427: avTitle()
1428: avRel()
1430: avText()
1431: avFetch()
1434: avRepo()
1439: avScan()
1441: page()
1442: next()
1446: avBuild()
1451: avView()
1452: avRun()
1453: avOpen()
1454: avKeep()
1455: avPush()
1475: avClose()
1480: fsInit()
1485: fsCompare()
1488: fsLine()
1489: fsCheck()
1503: fsGhApp()
1512: fsGhAll()
1527: gsPlan()
1532: gsOpen()
1543: pendSet()
1544: pendRender()
1547: wfWatch() poll()
1551: wfRun()
1557: wfRender()
1574: hintDraw()
1577: dlMB()
1578: dlApk()
1581: fail()
1585: draw()
1587: pump()
1599: gcCopy()
1602: worker()
1608: fsAppDraw()
1612: fsZip()
1615: fsPutRun()
1624: go()
1629: usCheck()
1634: usRender()
1644: usBuild()
1645: usSync()
1662: ntAll()
1663: ntUnseen()
1664: ntBell()
1665: ntAdd()
1666: ntDraw()
1669: ntSeen()
1672: agoT()
1673: ntPoll()
1680: ntRel()
1688: ixAll()
1689: ixSave()
1690: touchMap()
1691: touchApp()
1692: ftMap()
1693: appInfo()
1695: ixIcon()
1696: ixDraw()
1700: ixOpen()
1701: ixBox()
1702: #ixq
1703: #ixl
1706: ixQDraw()
1707: ixStamp() z()
1708: ixSaveShots()
1711: axShots()
1716: ixText()
1728: fxDecor()
1741: axAdd()
1746: axSync()
1766: brNote()
1773: avaRender()
1779: avTab()
1786: dpIcon()
1787: dpList()
1790: dpAll()
1791: dpBuild()
1795: dpSum()
1796: dpActive()
1797: dpDraw()
1801: dpFiles()
1803: dpReload()
1804: dpOpenRepo()
1806: dpOpenItem()
1809: dpUp()
1810: dpDone()
1811: dpFail()
1812: dpToGh()
1817: dpToPhone()
1823: dpDel()
1846: dpEdit()
1853: dpExtra()
1862: rdFill()
1863: rdOpen()
1877: ghDot() set()
1889: asrcDraw()
1894: agNote()
1895: agDraw()
1898: agLoad()
1901: agOpen()
1918: dpRepoSlug()
1919: dpAskVis()
1920: fin()
1923: dpAllRepoNames() pg()
1924: dpPutRetry()
1925: dpAutoRepo()
1947: dpRepoToPhone()
1965: asFull()
1966: asIsHtml()
1967: asType()
1968: asIcon()
1970: asChips()
1972: asRepos() add()
1975: asEnter()
1978: asLoad()
1982: asRender()
1993: asSrc()
2010: hdFull()
2011: hdRepos() add()
2014: hdRaw()
2016: hdRead()
2017: hdCompile()
2023: hdFill()
2025: hdStatus()
2031: hdEnter()
2032: hdSave()
2052: hdHist()
2053: hdHistAdd()
2054: hdHistDraw()
2056: hdLive()
2070: hdPretty()
2071: hdCatDraw()
2076: hdCatLoad()
2088: pxParse()
2093: pxMerge()
2104: pxCheck()
2105: pxFiles()
2107: pxDraw()
2108: pxRun()
2110: pxShow()
2131: clr()
2148: hoMake()
2151: gkAsk() fin()
2154: gkFiles()
2155: gkCompare()
2157: at()
2160: gkRun()
2162: gkRun2()
2164: cant()
2174: hoPrep()
2206: dfMark()
2218: dpLinkOpen()
2238: bkIds()
2247: row()
2250: ntGo()
2264: keep()
2268: keepSame()
2278: ntAssets()
2281: tkOpen()
2285: no()
2291: deskOpen()
2299: helpNotes()
2313: ts()
2314: appT()
2315: twinTxt()
2317: twinMark()
2320: twinAG()
2321: twinPA()
2324: qLoad()
2329: qAll()
2334: qBuild()
2338: qSum()
2339: qAct()
2340: qDraw()
2344: qFiles()
2346: qEnter()
2347: qReload()
2348: qOpen()
2352: qUp()
2353: qDone()
2354: qToApp()
2363: qToPhone()
2374: qDel()
2376: dpPair()
2405: dpRefresh()
2413: dpAuto()
2422: bxLoad()
2423: bxSave()
2425: bxSecs()
2426: bxPrep()
2430: bxSet()
2431: bxItems()
2436: bxClosed()
2437: bxSetIt()
2438: bxSnap()
2439: bxApply()
2440: bxDraw()
2442: bxList()
2446: bxNums()
2476: name()
2481: fbAll()
2482: fbPut()
2483: fbFor()
2484: fbAdd()
2485: fbNote()
2486: fbVis()
2487: fbClear()
2488: fbShape()
2502: fbxDraw()
2527: HEAD_CLIENT()
2532: ls()
2533: cmp()
2534: el()
2538: openUrl()
2539: ready()
2540: st()
2541: done()
2542: upd()
2550: show()
2560: check()
2566: others()
2567: paintBtn()
2571: loadCat()
2573: grab()
2580: more()
2591: start()
