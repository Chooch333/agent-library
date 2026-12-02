---
title: "A Real Linux Machine Inside a Web Page - unkernel"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [unkernel]
brief_url: ""
draft: false
---
# A Real Linux Machine Inside a Web Page - unkernel

Discovery Brief · 2026-12-02 · written unattended (no chat, no questions) · second pass the same day

From a shared X post. It is a video post, read from its caption only, and this brief never describes what the video shows. The caption says unkernel.dev runs a full Linux kernel and distro in a browser tab, can run coding agents and even Chrome inside Chrome, and is fast. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **a kids-ed explainer or an artifact page wants a live Linux shell and the family's devices run a JSPI browser (iOS/iPadOS 27, Chrome or Edge 137+), or block 10 has a board on the desk**. The next step then is a test run that boots Alpine from the npm package, in Node and in a page. Nothing in the tech itself stops Claude using it. It is open source and free, and it runs from the command line with no screen.

## What it is

**In everyday words** (Assumed: our summary of the maker's pages)

- Every computer has a hidden layer called the **operating system**: Windows on most PCs, macOS on Macs, iOS on iPhones. Its heart is the **kernel**, the traffic controller that decides which program gets the processor, the memory, the files and the internet connection. Programs sit on top of it.
- **Linux** is the most widely used free operating system. It runs most of the world's websites and servers and sits inside every Android phone. Normally it needs a computer of its own, a rented computer in a data centre, or a heavy "pretend computer" program installed on your desktop.
- **unkernel puts a working Linux computer inside a web page.** You open a link, and in under a second the page shows a text window where you can type Linux commands, install programs and run them, exactly as if you had logged in to a real Linux machine. Nothing is installed on your device and no server does the work: your own laptop, tablet or phone runs it, inside the browser tab. Its files can survive a page reload.
- **How that is possible.** Modern browsers can run a fast, compact kind of program called **WebAssembly** (the same format that lets games and design tools run in a page). The maker translated the real Linux kernel into that format, so the browser runs Linux's own heart directly. Only the ordinary programs on top are imitated, step by step, by a small helper.
- **Why the post is excited.** Earlier "Linux in a browser" projects were either toy imitations or a whole pretend computer that ran slowly. This is the real Linux kernel, fast enough to start almost instantly and to run AI coding helpers, desktop programs, and even a second web browser inside the page.
- **A picture to hold on to:** a ship in a bottle that actually sails. The bottle is the browser tab; the ship is a full Linux computer.
- **What it is not:** it is not a website that connects you to a computer somewhere else. Everything happens on the device holding the page, which is why it needs a recent browser and why heavy number-crunching runs slower than on a real machine.

**For the record, the technical detail**

- **unkernel** is the Linux kernel (version 7.x) compiled into one WebAssembly file. A page gets a Linux machine with a shell, a package manager, a disk that survives a reload, internet access, a screen and sound. (Published: repo README, docs)
- The kernel runs as compiled wasm, not emulated. Only the user programs are emulated: ordinary arm64 Linux programs, so Alpine and Debian packages run unchanged. The emulated processor (kwemu, written in Zig) uses the kernel's own memory map. An **MMU** is the memory manager that lets programs copy themselves and share memory, so `fork` and similar calls behave as on real hardware. Hot code is compiled to wasm while it runs (a JIT). (Published)
- **What runs in it:** Node and npm, Python, curl, OpenSSL. On Debian, desktop apps such as Firefox, Chromium, Zed and Xfce open as windows of the page, drawing on the page's WebGL2 and WebGPU, which the maker says is enough for 3D games and for llama.cpp and Ollama. x86 programs run through box64 or qemu-user. The page can also reach real hardware: serial boards (esptool, arduino-cli, MicroPython), Bluetooth and USB devices through Web Serial, Web Bluetooth and WebUSB. (Published) "Chrome inside Chrome" in the post matches the maker's Chromium-as-a-window feature. That coding agents run in it is Assumed from Node and npm working.
- **Three ways to use it:** the demo page at unkernel.dev; `npx unkernel` in a terminal; and an **SDK** (a code library) called `unkernel` on npm, for Node 24+ and browsers. The SDK can boot a machine, run a program and get its output (`exec`), open shells, mount host folders inside the guest, add host commands the guest can call, reach servers in the guest, read the screen's pixels (`frame()`), and save and resume a running machine. A scripted run (type on a timer, stop on a timeout, report how it ended in the exit code) suits tests. (Published: README, SDK docs)
- **Speed (the maker's own numbers):** the Alpine prompt appears 0.3 s after `node` starts, and the page downloads about 10 MB. System calls and `fork` cost close to native, but CPU-heavy programs are well behind native (`apk add python3` takes about 3.4 s). (Published, maker-measured)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| unkernel | Shelf | A kids-ed explainer or an artifact page wants a live Linux shell and family-players run a JSPI browser (iOS/iPadOS 27, Chrome or Edge 137+), or b10 has a board on the desk (web-serial's when); then a test run booting Alpine from the npm package in Node and in a page |

## Where it fits

- Harness steps: s06 Make on screen, where the stop is "PC apps it cannot operate". Linux desktop programs run as windows of a page that Claude can drive through the SDK (run commands, send keys, read the screen's pixels). s07 Check on screen, because `frame()` gives the guest screen as an image Claude could look at. (Published for the features; Assumed for the fit)
- Blocks: b20 Virtual PC in the cloud. This is a virtual PC that needs no cloud server and runs on whatever device opens the page. b10 Electronics bench: board tools such as esptool and arduino-cli run from a page through Web Serial and WebUSB. (Assumed)
- Stack parts: `kids-ed` (explainers with a real, live shell), `family-arcade` (Linux programs or games in a page, heavy), `family-players` (the devices pages run on, which need a recent browser), and `chats` (artifact pages that carry a Linux machine). (Assumed)
- It would replace: nothing that runs today. Claude Code cloud sessions already have a real Linux machine. It would sit beside them for the cases where the machine has to live in a page or on the viewer's device. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running needs it. Every Claude Code cloud task already runs on Linux.
- **Later:** The same small Linux machine could run in two places: a kids-ed explainer, where a child types real commands, and the night-builds check, which runs those exact commands from a script and compares the output, so the page's claims are tested against a real machine (Inferred). Once b10 has a board on the desk, a page could hold the board tools and push a program to the board over Web Serial with nothing installed; with web-serial and buildpcb, a board designed from a sentence could be loaded and read back from one page (Inferred). Two things would have to change first: family-players need a JSPI browser, and the kernel files need to load from a pinned version on an allowed code host so an artifact page can carry the machine (Inferred).
- **Cannot:** run in browsers without JSPI, the browser feature that lets wasm pause and resume. It needs Chrome or Edge 137+, Firefox 153+, Safari 27+, or iOS/iPadOS 27, so older family devices are out. It also cannot take inbound network connections, use UDP beyond DHCP and DNS on a page, or use IPv6. It cannot run CPU-heavy programs at native speed, and it cannot keep going after a wasm crash in the kernel, which ends the session. (Published: README "Known limits", browser table)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude builds the page or script, and the family or Charles opens the page. (2) Which job: giving a web page, or a Node script, a real Linux machine it controls, with no server behind it: a live shell in an explainer, a throwaway machine for a scripted run, board tools from a page. (3) Worth a test now: not until a page wants a shell; then a small one.

## What we checked

Read on the first pass: the saved post (caption and the linked page's title and description), unkernel.dev itself, its `llms.txt` index, its GitHub repo, its docs introduction and SDK pages, its npm page and its open issues. Also read: the 2025 Linux-to-WebAssembly port it grew from (the LWN mailing-list post) and the older tombl/linux port. A related directory listing and a fork proved not useful. Four built-in web searches looked for outside work. unkernel.dev's demo page did not load in the fetcher: its stylesheet returned 404 and the boot script failed (a second load on this pass failed the same way). The page says it needs Chrome or Edge 137+ or Safari 27+ anyway. So the demo itself was not seen working. This second pass fetched nothing new for unkernel: it re-judged the use and rewrote the opening section, and the first pass's sources already covered both.

Ground facts: made by Pooya Parsa (pi0), under the `pithings` GitHub org, sponsored by Vercel. The kernel, emulator and patches are GPL-2.0-or-later. The SDK and page are MIT. The npm package is "MIT AND GPL-2.0-only". It is free, with no licence key. Version 0.3.0-261130-3ef745b was published 2026-11-30; there are 22 npm versions and 4 dependents. The repo has 285 commits, 5.6k stars, 422 forks and 24 open issues, the oldest opened 2026-11-16, so it has been public for about two and a half weeks. The poster leads Vercel, the project's sponsor, so the post is not an independent review (Assumed: from the maker's credit line). Claude can run it with no screen: `npx unkernel` with scripted input and exit codes, and the SDK in Node 24+ (Published). Whether the cloud workspace's Node and headless browser meet those versions is not known (see Test run). Tech Scout was seated on the first pass and again on this pass (Claude in the Tech Scout role); it kept "Later", could_unlock and the come-back-when as they were.

## What else does this job

- **Claude Code cloud sessions' own Linux**: what Claude does today for any Linux work. (Assumed)
- **Whole-PC emulators in the browser** (v86, JSLinux, container2wasm, QEMU's wasm build): faithful but slower, per the maker's comparison. (Published: maker's table)
- **POSIX runtimes for wasm** (WebContainers, Wasmer WASIX, BrowserPod): fast, but programs must be rebuilt for wasm or be JavaScript. (Published: maker's table)
- **Linux ports without an MMU** (Joel Severin's linux-wasm, tombl/linux): the real kernel, but programs must be rebuilt and `fork` is limited. unkernel's kernel port grew from linux-wasm. (Published: maker's credits, LWN, tombl/linux)
- **Hosted Linux sandboxes on a server**, such as a cloud sandbox service. (Assumed)

## What others are building with it

- An outside user ran GZDoom (a Doom game engine) inside unkernel through its guest Vulkan on the browser's WebGPU. They reported it running at about half its frame rate on 0.2.0 (issue #82 on the maker's tracker, 2026-11-29). Shown running, slowly. (Published: issue title only)
- Another embedded the SDK in a Next.js app built with Turbopack, and the build failed on how the package finds its own files (issue #84, 2026-11-29). Not shown working. (Published: issue title only)
- Web searches found nothing outside the maker's tracker. The maker keeps a "Projects using unkernel" issue (#63), which was not read.

## Requirements check

- **arch-renders:** not this tool's job. It makes no stills or clips. (Assumed)
- **game-dev** ("looks like a real game"): not this tool's job. The games are browser Three.js, which needs no Linux underneath. (Assumed)
- **family-arcade:** not this tool's job today. A Linux game in a page is possible (guest GL and Vulkan), but it means a 10 to 78 MB download and needs a recent browser on every family device. (Published for the sizes and browsers; Assumed for the fit)

## Risks and cover

- **Next.js build break (issue #84).** cbrain-ui-app and family-arcade are Next.js sites. Cover: host the kernel file as a plain static asset, or load it in a separate page, until the issue is fixed. (Published for the issue; Assumed for the cover)
- **The browser network goes through a Wisp proxy** (a relay that carries the guest's connections over a WebSocket). The proxy sees addresses and any unencrypted bytes, and the default one accepts only known sites. Cover: run our own proxy, or turn the network off for pages that do not need it. (Published)
- **GPL kernel shipped in a public page.** Cover: keep the maker's THIRD-PARTY notices and a link to the source with the page. (Published for the licences; Assumed for the cover)
- **Fast version churn**: 22 npm versions in about two weeks, with a date in each version string. Cover: pin one version. (Published for the churn; Assumed for the cover)
- **Worker mode, which runs the kernel off the page's main thread, is marked experimental.** Several CPUs need a cross-origin isolated page, meaning special server headers. Cover: start on one CPU. (Published)

## If adopted

What gets built: a small pinned unkernel piece in a kids-ed explainer kit or an artifact page, booting Alpine with a scripted first command, with the network off or through our own proxy. Dollars: $0 for the software; a self-hosted proxy is hosting only (Assumed). His hours: none beyond opening a test page on a laptop and an iPad. Proof of done: the page boots to a shell on both devices, runs one scripted command, and shows a plain message on a device too old for it. (Assumed)

## Test run, if we do one

- The one test problem: boot unkernel and run a scripted command, reading back its output and one screen frame, from Node and from a page.
- Input: `npx unkernel --timeout 60 --input '...'` and a small SDK script with `exec()`; then a static page that boots Alpine from the npm package.
- Variants worth comparing: CLI vs SDK in Node; page on one CPU vs worker mode with several CPUs; network off vs through a proxy.
- Questions only a test can settle: does the chat workspace have Node 24+ and a headless browser with JSPI; boot time and memory on an iPad and a family laptop; does it build inside a Next.js app given issue #84; can a command-line coding agent install and run inside the guest as the post suggests.
- Run place: the chat workspace (Node CLI and its headless browser).

## Sources

- The shared X post's caption and linked-page title, saved by the Post Reader
- unkernel.dev — read 2026-12-02 (page assets failed to load in the fetcher, twice)
- unkernel.dev/llms.txt — read 2026-12-02
- github.com/pithings/unkernel — read 2026-12-02
- docs.unkernel.dev/raw/index.md — read 2026-12-02
- docs.unkernel.dev/raw/sdk.md — read 2026-12-02
- npmjs.com/package/unkernel — read 2026-12-02
- github.com/pithings/unkernel/issues — read 2026-12-02
- lwn.net/Articles/1044787 (Port of Linux to WebAssembly, Joel Severin) — read 2026-12-02
- github.com/tombl/linux — read 2026-12-02
