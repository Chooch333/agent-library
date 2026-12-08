---
title: "Linux Machine in a Page or Script - unkernel"
type: rd-report
brief: unkernel
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [unkernel]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/linux-in-page-unkernel/ (boot log, SDK timings, network check, both test scripts; not in this repo)"
draft: true
---
# Linux Machine in a Page or Script

## unkernel · 0.3.0-261207-8a09fc1 (npm, Node 24.22.3)

**Test problem:** Study whether unkernel boots a real Linux machine from its npm package and runs scripted commands fast enough to back a kids-ed shell or a throwaway test machine.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**unkernel** is the real Linux kernel (version 7.3.8 in this build) compiled into **WebAssembly**, the compact program format browsers and Node can run directly (Tested). Only the ordinary programs on top are imitated by a small helper that understands arm64 (phone-style) Linux programs, so Alpine and Debian packages run unchanged (Published). It ships as one npm package with three entry points: a command line (`npx unkernel`), a code library (the **SDK**) for Node, and a browser build (Published). It is new and unproven: the npm package first appeared on 2026-11-12 and has had 24 versions since (Published).

### How it runs

- **Where:** in Node 24 or newer on any machine, or in a browser tab with **JSPI** (the browser feature that lets WebAssembly pause and resume: Chrome or Edge 137+, Firefox 153+, Safari 27+, iOS/iPadOS 27) (Published). In this workspace: Node 24.22.3, no browser (Tested).
- **Subscription cost:** none. **Cost to run:** \$0 (Tested).
- **How Claude controls it:** the command line with scripted input, a timeout and an exit code, or the SDK's `createKernel()` and `exec()`, which return a program's output and exit code (Tested).
- **Licence:** "MIT AND GPL-2.0-only" on npm: the kernel is GPL, the SDK and page are MIT (Published).
- **Needs:** Node 24+ (Node 22, this workspace's default, is refused by the package's engine rule) (Tested); the distro image (Alpine 3.9 MiB) is downloaded on first use from the maker's release and checked (Tested); a network path the guest can use (see 04).

## 02 Findings

It works, and it is fast to start. From a fresh npm install, the base shell booted, ran four commands and powered off in **0.66 s**; Alpine booted, ran commands and powered off in **1.4 s** including downloading its image. Through the SDK, a new machine was ready in about 0.1 s and the first `exec()` answered in 0.3 to 0.5 s; a later command took 6 to 11 ms, and 200 program starts took about a quarter of a second. Pure processor work is the weak spot: a 200,000-step shell loop took about 9 s against 0.5 s natively. The guest's own network could not reach the internet here, because this workspace only lets traffic out through a proxy the guest does not use; that is a fact about the workspace, not the tool. The browser half was not tried (no browser here). Verdict: **Shelf**, unchanged; the come-back-when (a page that wants a live shell, and family devices on a JSPI browser) still governs, and the Node half is now proven.

**1.4 s** · Alpine boot, scripted commands and power-off, image download included (Tested)

**≈ 0.3 s** · from `createKernel()` to the first command's answer through the SDK (Tested)

**≈ 17×** · slower than native on a pure shell loop (9.2 s vs 0.5 s; busybox shell vs bash, so rough) (Tested)

### Inputs the workflow must supply

- Node 24 or newer wherever it runs (Tested).
- A pinned package version, since versions arrive almost daily (Published).
- For a page: the kernel and distro files served as plain static files, and a JSPI browser on the viewer's device (Published).
- For network inside the guest: a Wisp relay (a WebSocket proxy) or a host whose sockets reach the internet directly (Published; Tested that this workspace's don't).

### Harness the Total Harness project needs to build

- A small runner script (the one saved with this test is a start) that boots Alpine, runs a list of commands and returns their output, for any night-builds check that wants a throwaway Linux machine.
- For a kids-ed shell: a page piece that loads the kernel from a pinned static copy and shows a plain message on browsers without JSPI.
- A guest network route when one is wanted: our own Wisp relay, or none.

## 03 Experiment parameters

We installed the published npm package in an empty folder, booted it from the command line and from the SDK, ran scripted commands, and timed each step.

**Test input:** `unkernel@0.3.0-261207-8a09fc1` from npm; the maker's Alpine image for that version (Tested).

**The test:** (1) command line, base shell, no network, four scripted commands, timeout 40 s; (2) command line, Alpine, no network, scripted commands; (3) SDK in Node: boot Alpine, `exec()` uname, a checksum on piped input, a 200,000-step shell loop, 200 program starts; (4) the same with the guest network on, then `apk update`, `apk add python3` and a web fetch.

**Capabilities tested:** boot without a screen; scripted input and exit codes; SDK `exec()` with input and output; program start speed; processor speed; image download and check; guest network.

**Capabilities not tested:**

- The browser page, because this workspace has no headless browser installed, and fetching one is outside the registries a lab test may use.
- Installing packages inside the guest, because the guest's network could not resolve names here (workspace limit, see 04).
- Debian (78 MB image), desktop apps, the screen (`frame()`), saving and resuming a machine, several processors: not needed for the question, left for the page test.
- A coding agent inside the guest, because it needs the guest network and an account.

**Output:** boot log, SDK timings as JSON, network check log.

**Settings:** `--no-net` unless stated; one processor; data kept in memory (no data disk).

**Machines:** this cloud workspace (Intel processor, Linux), Node 24.22.3 (Tested).

**What we measured:** wall-clock time per step; the kernel's own counters (`--stats`); exit codes.

**Side checks:** the checksum of "hello" matched the known value; the loop counted to 200,000; every run exited with code 0 (Tested).

**Saved test files:** private project files, `lab-outputs/linux-in-page-unkernel/`: `cli_alpine_boot.log`, `sdk_alpine_node24.json`, `net_check.log`, `sdk-test.mjs`, `net-test.mjs`.

## 04 Results by test environment

### Node 24 command line, base shell and Alpine

Cloud workspace · Node 24.22.3 · one processor · **Verdict: Shelf**

- **Install:** 0.6 s, 18 MB, one package with no dependencies (Tested)
- **Base shell:** boot, four commands and power-off in 0.66 s wall; the kernel itself ran 0.33 s (Tested)
- **Alpine:** 1.4 s wall including a 3.9 MiB image download, checked against the release list (Tested)
- **Cost:** \$0
- **Quality:** Real Linux 7.3.8 kernel, Alpine 3.24, 2 GB guest memory reported; every scripted command gave the right answer (Tested).
- **Verdict note:** Works headless as the brief hoped; nothing running needs it yet.

### Node 24 SDK, Alpine

Cloud workspace · SDK `createKernel()` and `exec()` · **Verdict: Shelf**

- **Machine ready:** 101 to 144 ms over three runs (Tested)
- **First command:** 281 to 471 ms (Tested)
- **Later command:** 6 to 11 ms (Tested)
- **200 program starts:** 195 to 273 ms (Tested)
- **200,000-step shell loop:** 8.5 to 9.2 s, against 0.5 s for bash natively (Tested)
- **Cost:** \$0
- **Quality:** Output and exit codes came back clean through `exec()`; a good fit for scripted checks, a poor fit for heavy computing inside the guest (Tested).
- **Verdict note:** Ready to back a scripted throwaway Linux machine the day a check needs one.

### Node 24 SDK, guest network on

Cloud workspace · host sockets (`directBackend`) · **Verdict: Shelf**

- **Result:** the guest could not resolve any internet name ("DNS: name does not exist"); `apk` found no package lists (Tested).
- **Why:** this workspace lets traffic out only through a proxy, which the guest's own network does not use (Assumed).
- **Cost:** \$0
- **Verdict note:** Not a fault in unkernel; a run place with direct internet, or a Wisp relay, is needed for guest installs.

### Browser page

Not run · **Verdict: Shelf**

- **Result:** not run; no headless browser in this workspace. The maker lists JSPI browsers only (Published).
- **Verdict note:** The page half, and phone and tablet speed, stay for the come-back-when test.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Nothing running needs it (Assumed).

### Later

- A throwaway Linux machine in a Node script for night-builds checks, booting in about a second with no server (Tested for the boot; Assumed for the use).
- A live shell in a kids-ed explainer, once family devices run a JSPI browser (Assumed).
- Board tools from a page over Web Serial, once block 10 has a board (Published for the feature; Assumed for the use).

### Cannot

- Run fast for heavy computing: about 17× slower than native on a shell loop (Tested).
- Run in browsers without JSPI, or in Node before version 24 (Published; Tested for Node 22's refusal).
- Take inbound connections, IPv6, or UDP beyond DHCP and DNS (Published).

## 06 Requirements check

- **arch-renders:** not this tool's job; it makes no stills or clips (Assumed).
- **game-dev and family-arcade:** not this tool's job; the games are browser Three.js and need no Linux underneath (Assumed).

## 07 Risks and cover

- **Version churn:** 24 versions in under four weeks (Published). Cover: pin one version and its image.
- **GPL kernel in a public page:** cover: keep the maker's third-party notices and a source link with the page (Assumed).
- **Next.js build break** (the brief's issue #84): cover: serve the kernel as a plain static file (Assumed).
- **Guest network goes through a relay** that sees addresses and unencrypted bytes: cover: run our own relay or turn the network off (Published for the relay; Assumed for the cover).

## 08 If adopted

- **What gets built:** the runner script for scripted checks, and later a pinned page piece for one explainer.
- **Dollars:** \$0 (Tested for the software).
- **Charles's hours:** none for the script; a few minutes opening a test page on a laptop and a tablet for the page (Assumed).
- **Proof of done:** a night-builds check boots Alpine, runs its commands and reads back their output; a page boots to a shell on two family devices and shows a plain message on an old one.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: A Real Linux Machine Inside a Web Page (unkernel), 2026-12-02.
- npm registry entry for `unkernel` (version, licence, engines, 24 versions, first published 2026-11-12), read 2026-12-08.
- The package's own README and command-line help (SDK, distro download, `exec()`), read 2026-12-08.
- github.com/pithings/unkernel (browser table, known limits), read 2026-12-08 from a stored copy dated 2026-11-16; its star and release counts were stale and are not used.
- Test outputs: private project files, `lab-outputs/linux-in-page-unkernel/`, 2026-12-08.
