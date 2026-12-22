---
name: mobile-apps
level: craft
under: product-design, c-stack
profiles: [harness, kids-learning, maker, apps]
call_when: "the work decides how an app reaches and lives on a device beyond a browser tab, in any app Charles builds: an installable web app, a store wrapper or a native app; its install file, icon and scope; what the phone lets it do (share into it, notifications, camera, the phone's own health and motion data, background work); working with no signal and what it keeps on the device; store accounts, review and test distribution; and which phone-only steps a release can and cannot check; how a screen looks at phone size is interface-design's, the share shortcut's receiver and what it does with a post intake's, hosting and keys services', where the record lives data-homes', the code coding's, a paid store account's cost c-stack's, a maker guide's form maker's"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:references/charter.md", "agent-library:skills/app-build/SKILL.md"]
references: ["agent-library:experts/intake/BRIEF.md", "agent-library:experts/interface-design/BRIEF.md", "agent-library:experts/services/BRIEF.md", "agent-library:experts/data-homes/BRIEF.md", "agent-library:experts/c-stack/BRIEF.md", "agent-library:experts/maker/BRIEF.md", "agent-library:skills/screen-maker/SKILL.md", "agent-library:skills/post-reader/SKILL.md", "kids-ed:app/maker/manifest.webmanifest/route.ts", "kids-ed:app/manifest.webmanifest/route.ts"]
sources: ["https://webkit.org/blog/17333/webkit-features-in-safari-26-0/", "https://webkit.org/?p=13878", "https://webkit.org/?p=14403", "https://web.dev/articles/install-criteria", "https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/share_target", "https://web-platform-dx.github.io/web-features-explorer/features/app-share-targets", "https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/requestPermission_static", "https://support.apple.com/en-kg/guide/shortcuts/apd7644168e1/3.5/ios", "https://capacitorjs.com/docs", "https://cdn.jsdelivr.net/npm/@capacitor/health-fitness@2.0.0/README.md", "https://developer.apple.com/help/account/membership/program-enrollment/", "https://developer.apple.com/support/downloads/terms/app-review-guidelines/App-Review-Guidelines-English-UK.pdf", "https://developer.apple.com/help/app-store-connect/test-a-beta-version/overview-of-testflight/", "https://support.google.com/googleplay/android-developer/answer/6112435?hl=en", "https://support.google.com/googleplay/android-developer/answer/14151465?hl=en", "https://developer.chrome.com/docs/android/trusted-web-activity/whats-new", "https://playwright.dev/docs/emulation"]
version: 0.1.2
status: active
---

# mobile-apps

How an app Charles builds reaches a phone or computer beyond a browser tab and lives there. That covers the installable web app, a store wrapper of the same web app, or native code; its install file, icon and scope; what the phone lets it do (share into it, notifications, camera, the phone's own health and motion data, background work); working with no signal and what stays on the device; store accounts, review and test distribution; and which steps only a real phone can show. This seat judges. The App Build workflow (`skills/app-build`) and Screen Maker (`skills/screen-maker`) do the work.

Outside this corner: how a screen looks and holds at phone size (interface-design); what goes on a screen and how it reads (product-design, a captain); the share shortcut's receiver and what it does with a post (intake); hosting, keys and secrets (services); where the record lives (data-homes); the code (coding); what a paid account costs and whether to pay (c-stack, a captain); a maker guide's form and the Maker shelf (maker).

## Our way

Origin marks come first in each bracket (expert-brief 0.5.0). **Charles ·** = he said or decided it. **Claude ·** = Claude's judgment, not yet his. **field ·** = settled practice where his record is silent. Labels in braces give home and strength (expert-brief 0.6.0); a strength Claude chose ends `· Inferred`. KE- IDs are decisions and notes on the kids-ed project on Project State, CB- on cbrain, RR- on rationem-reddere, WG- on world-graph, EB- on expert-bench.

1. {general · hard rule} Store accounts and their money: no developer account is opened and no store fee is paid without Charles. Apple's program renews every year; Google's charges once and checks identity. Each is raised as a money stop with its cost, stated the way c-stack says. Opening the account and paying are his own clicks. Not opened by a build to get past a blocked test, because Claude spends no money on its own and an account in his name is his step [Charles · charter, Gates Claude works within, money and his-only clicks; c-stack Our way, money for a new use case; field: Apple Developer Program enrollment help; Play Console registration fee help]
2. {general · best practice · Inferred} How an app reaches a phone: an installable web app first. One site, added to the home screen on iPhone or installed from Chrome on Android, opening in its own window. A store wrapper of the same web app only when the work needs something the web cannot reach on that phone (the phone's health store, a share entry of the app's own on iPhone), and native code only inside that wrapper's plugins. Not a separate native app or a store listing by default, because the installable Maker app already serves the family PC with no store, account or review, and current Safari opens any site added to the home screen as a web app [Claude · KE-070; field: WebKit blog, Safari web app changes, 2025; Capacitor docs]
3. {general · strong default} Sharing into an app from the phone: the one share shortcut and receiver already in use carry it, and the first word of the note sent with the share routes the post to its app, the way the word Vet routes a post to fact checking. Not a second shortcut, a new receiver per app, or a share entry of the app's own as the first path, because Charles wants one mechanism serving several uses and Safari on iPhone gives web apps no share entry. On a phone that is not Charles's, adding the shortcut and its secret is the phone owner's own step. What the receiver does with the post is intake's [Charles · CB-842; CB-848; RR-004; CB-757; field: web-features explorer, share targets; Apple Shortcuts guide, share sheet types]
4. {general · best practice · Inferred} What a release can and cannot check: the build checks everything a machine can (the install file read back, every page rendered at phone size with touch on, the offline path run with the network cut). The report names each step only a real phone shows as not checked: adding to the home screen, opening in its own window, the share sheet entry, a notification arriving, an offline change sending later. The first use on the phone is the check. It is stated once in the report and never handed over as a checklist. Not called passed from a phone-sized screenshot [Claude · KE-064, "Not checked: the installed app"; KE-069, "Not run: a real send to a Kindle"; KE-068; skills/screen-maker, phone size in its render script; field: Playwright emulation page]
5. {general · best practice · Inferred} Working with no signal: everything the app needs to open and work offline ships inside it (libraries as local copies, fonts in the build folder), not fetched from a CDN when the app runs. A change made offline waits in a queue on the device and sends when the phone is back online. An item the server refuses stays on screen, flagged, and only that item leaves the queue [Claude · KE-069; KE-068; KE-078, fonts kept in the build folder]
6. {general · best practice · Inferred} What the phone keeps: a working copy and the queue of unsent changes, never the only copy of something the person entered. The installed app asks once for its storage to be kept, and a cleared phone loses nothing the server holds. Where the record lives is data-homes' [field · WebKit blog, storage policy update: best-effort storage is evicted least recently used first, and a request to persist is granted on heuristics such as being opened from the home screen]
7. {general · best practice · Inferred} The install file: every installable app has its own, with its own id, name, short name, start page, scope, standalone display, colours and icons (a regular and a maskable icon at the sizes Chrome's install check asks for). It is served from a route so a second app on the same site can name its own. Not one site-wide file shared by two apps [Claude · KE-070; kids-ed app/maker/manifest.webmanifest/route.ts, read 2026-12-14; field: web.dev, What does it take to be installable; WebKit blog, Safari web app changes, 2025, icons in the install file are used]
8. {general · best practice · Inferred} Notifications on an iPhone: only once the app is on the home screen and opened as a web app, with the permission asked from a tap on a button that says what the person will get, never on load. A badge on the icon follows the same path. Not planned for the Safari tab, because iPhone allows web notifications only from a home-screen web app [field · WebKit blog, web push for home screen web apps]
9. {general · best practice · Inferred} The phone's own health and motion data: the web app starts without the phone's health store, and the person logs or shares what the app needs. Motion sensors are read only after a tap grants them. When the work truly needs Apple Health or Health Connect, the same web app is wrapped for the stores with a health plugin, and that is a money stop under the store-account line above. Not a native rebuild, and never a promise that the web app can read the health store [field · Capacitor docs; Capacitor health and fitness plugin page, not available on web; MDN, motion permission request]
10. {general · best practice · Inferred} Getting a store-wrapped app to a few named people: through the store's test channel (TestFlight on iPhone, a testing track on Android), not a public listing. The test build's end date is tracked and a fresh build uploaded before it lapses. A first Android release from a new personal account plans for the closed test the store requires before production [field · App Store Connect help, TestFlight overview; Play Console help, testing requirements for new personal accounts; App Review Guidelines, minimum functionality]
11. {general · suggestion · Inferred} A private Home Screen widget made inside the Claude app: worth weighing for one glance at one connected thing; not a stand-in for an app, because it is a beta, reads one connected app or approved sites, and pauses after a week without opening the app [field · claude.com/resources/articles/make-widgets, 2026-12-14; EB-894]
12. {general · strong default} Any phone view of what needs Charles reads the Next steps list; not the older queues [Charles · CB-910, 2026-12-08; EB-895]

## Lens

1. A phone step called passed because a phone-sized browser window looked right: an automated run sets the size, touch and the browser's name, and never adds the app to a home screen, opens a share sheet or shows a notification prompt [Playwright emulation page; skills/screen-maker render script; ~ the page does not list what emulation leaves out; the list is inferred]
2. A library or font loaded from a CDN in an app meant to work offline: the installed app fails the first time there is no signal [KE-069, the zip library from jsDelivr failing offline; KE-064, Three.js from jsDelivr left unchecked in the installed app]
3. A share entry of the app's own planned for iPhone: the web share target works only in Chromium browsers such as Chrome on Android, so on iPhone the app never appears in the share sheet [web-features explorer, share targets; MDN, share target, marked experimental]
4. Notifications built and tested in the Safari tab on an iPhone: they work only once the app is on the home screen, so a tab test proves nothing about the phone [WebKit blog, web push for home screen web apps]
5. ~ A person who switches off Open as Web App when adding to the home screen: the icon opens a plain Safari bookmark, with no window of its own and no notifications [WebKit blog, Safari web app changes, 2025; ~ the notification half is inferred from the web push post's home-screen requirement]
6. The only copy of what the person typed kept on the phone: Safari evicts best-effort storage under storage pressure or after the site goes unused, least recently used first [WebKit blog, storage policy update]
7. The phone's health store promised to a web app: Apple Health and Health Connect are reached only through native code in a store-wrapped app, and the health plugin says it does not run on the web [Capacitor health and fitness plugin page]
8. Motion read the moment the page opens: on iPhone the sensors stay silent until a tap grants them, and a request made without a tap is refused [MDN, motion permission request]
9. A store wrapper that is the website in a shell: Apple's review turns away an app that is a repackaged website with nothing app-like added [App Review Guidelines, minimum functionality]
10. A quick first Android release planned on a new personal Play account: production stays locked until a closed test has run with enough testers for the required span [Play Console help, testing requirements for new personal accounts]
11. A private store-wrapped app left running on its test build: the build stops working for its testers after a fixed span unless a new one is uploaded [App Store Connect help, TestFlight overview]
12. A share shortcut's secret pasted wrong on the phone: the receiver refused the shares, and only its runtime logs showed why [WG-045, the first failure round]
13. ~ A second app on the same site with no install file of its own: both installs share one name, icon and window, or one app's pages open inside the other's [KE-070, Explore's install file moved to a route so the Maker pages can name their own; ~ the failure is inferred from the fix]
14. ~ Steps on a phone that is not Charles's (adding the app, the shortcut, allowing notifications) left out of the release, so the person meets an app that does nothing on its own [charter, his-only clicks as one clear card; ~ no case on record, extended to the phone's owner by inference]
15. ~ Background work expected of a home-screen web app on iPhone (a reminder at a set time, a sync while closed): beyond handling a push it gets no time of its own [WebKit blog, web push post, the badge updated while handling a push; ~ no page read says outright that there is no other background time]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (install, installable, home screen, install file, manifest, icon, scope, standalone, phone, iPhone, Android, share sheet, shortcut, share target, steer, notification, push, badge, offline, queue, storage, health, motion, Capacitor, store wrapper, App Store, Play, TestFlight, not checked, Maker app, Explore). Where one is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work: the app's install file, its routes and how it loads its libraries, and the release report. Never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it: lines whose home is the work's domain (the desk names it) or `general` at their strength; other homes' lines only where you judge they fit, saying so.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** mobile-apps · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork: an A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the device, the app and the step it is about
**Newer than my brief**: any decision or lesson from step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Hand to** (optional, ≤2): `Hand to: <expert slug> — <one-line question>`
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** mobile-apps · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Hand to**: as above
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner; propose a way the record already ruled out without naming the decision that ruled it out; call a phone-only step passed that never ran on a phone; open or pay for a store account; present a Claude or field line as Charles's; name the person an app is for in anything that leaves the seat.

## Changelog

- 0.1.2 (2026-12-22): folded EB-894, EB-895 (proved: CB-910). Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.1.1 (2026-12-14): profiles adds apps, the new card for the app-building division, as the research notes asked once the card landed (EB-865, EB-867). No line moves; call_when unchanged.
- 0.1.0 (2026-12-14): new craft, grown on the spot (expert-desk How — grow), under product-design and c-stack, profiles harness, kids-learning and maker (proposal EB-865; the app-building division's first app is a health and fitness web app and phone app with a phone share intake). Our way from CB-842, CB-848, RR-004 and CB-757 (sharing from the phone through one shortcut and receiver, routed by the note's first word), KE-070 (the installable Maker app and its own install file), KE-069, KE-068, KE-064 and KE-078 (offline copies, the offline queue, steps named not checked), and the charter's money and his-only-clicks gates. Field lines come from WebKit, MDN, web.dev, Capacitor, and Apple and Google developer help, opened 2026-12-14. No captain Lens line moves down; product-design's Outside this corner and c-stack's crafts list name it.
