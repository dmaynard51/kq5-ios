# King's Quest V on iOS

**Play King's Quest V: Absence Makes the Heart Go Yonder on your iPhone or iPad** — the
complete, original DOS game running in DOSBox, booting straight into the game with a crown
icon and touch controls built for a point-and-click adventure.

It's built on [dospad](https://github.com/litchie/dospad) (the open-source iOS DOSBox,
GPLv2), cloned and patched at build time, plus **your own** copy of King's Quest V.

> **You must own King's Quest V.** It isn't free, so **no game data is included in this
> repo** — you bring your own copy (GOG sells it, standalone or in the *King's Quest
> Collection*). The DOSBox app is cloned + patched at build time, not re-hosted here.

## 📸 Screenshots

King's Quest V running in DOSBox on an iPhone, with the point-and-click touch controls:

<p align="center">
  <img src="screenshots/kq5-2.png" width="480" alt="Exploring the forest" />
</p>

<p align="center">
  <img src="screenshots/kq5-1.png" width="300" alt="King's Quest V" />
  &nbsp;&nbsp;
  <img src="screenshots/kq5-3.png" width="300" alt="King's Quest V" />
</p>

## 🚀 Install (on a Mac)

Requires a **Mac** with **Xcode** and **git** (no Mac? see
[💻 No Mac?](#-no-mac-install-the-prebuilt-ipa) below). **No paid Apple Developer account
($99/yr) is needed** — see [💸 No paid Apple account needed](#-no-paid-apple-account-needed).

**1. Get your KQ5 game files.** GOG only ships a *Windows* installer, but you can pull the
DOS files straight out of it on your Mac — no Windows needed — with `innoextract`:

```sh
brew install innoextract
innoextract --gog -d ~/kq5-data "setup_kings_quest_5_..._.exe"    # your GOG installer
```

The game files (with **`SIERRA.EXE`** + the `RESOURCE.*` files) land in `~/kq5-data`.

**2. Build + install:**

```sh
git clone https://github.com/dmaynard51/kq5-ios.git
cd kq5-ios
dosbox/build-ios-dosbox.sh "" ~/kq5-data       # "" = auto-detect Team ID; 2nd arg = your game folder
```

It auto-detects your Apple Team ID, clones the iOS DOSBox, patches it to auto-run KQ5,
brands it with the crown icon, **strips the extra app-extension** (so a free Apple ID
signs just one target), builds, signs, installs, and copies your game files onto the
device (also fixing the save directory so **Save** works). First run: **trust the app
once** under **Settings ▸ General ▸ VPN & Device Management**, then reopen — it boots
straight into the game.

(Find your Team ID if auto-detect fails: `security find-identity -v -p codesigning`.)

## 💸 No paid Apple account needed

**You do _not_ need the $99/year Apple Developer Program.** Installing an app you built
onto **your own** device is free with any Apple ID (Apple's "free provisioning"). If Xcode
pushes you toward a paid membership to *"register a device,"* that's the command-line
signer failing on a free account — **not** a real requirement. The build **strips dospad's
Thumbnail app-extension** so there's only one target to sign (the usual free-account snag),
and if CLI signing still fails the script prints the exact free **Xcode ▸ Run ▶** steps.
Free Apple IDs re-sign every 7 days (AltStore auto-refreshes) and allow ~3 sideloaded apps
at once.

## 💻 No Mac? Install the prebuilt IPA

No Mac or Xcode needed — download the prebuilt app and sideload it from **Windows, Linux,
or Mac** with a **free Apple ID**.

**1. Get the app.** Download **[KingsQuestV.ipa](https://github.com/dmaynard51/kq5-ios/releases/latest)** from Releases.

**2. Install it** (pick one):
- **[Sideloadly](https://sideloadly.io)** (Win/Mac/Linux) — plug in the phone, drag in the
  `.ipa`, enter your **free Apple ID**, click **Start**. Trust the cert on the phone under
  **Settings ▸ General ▸ VPN & Device Management**.
- **[AltStore](https://altstore.io)** — same idea, auto-refreshes the 7-day signature.
- **TrollStore** (no computer, if your iOS supports it) — open the `.ipa` in the Files app.

**3. Add your own game files.** Extract them from your GOG installer with
[innoextract](https://constexpr.org/innoextract/) (available on Windows/Linux/Mac). Then,
on the phone: **Files app → On My iPhone → King's Quest V** → copy the KQ5 files (the ones
with `SIERRA.EXE` + `RESOURCE.*`) into that folder's **root** (loose, not in a subfolder).

> ⚠️ **To make saving work**, open `RESOURCE.CFG` in that folder and change the
> `directory = \SIERRA\kq5` line to `directory = \` (the Mac build does this for you
> automatically). Otherwise KQ5's Save screen says "change directory / invalid."

**4. Open King's Quest V** — it boots straight into the game.

## 🤖 Play on Android

KQ5 runs well on Android through an existing DOSBox front-end + your own game files:

- **RetroArch + DOSBox-Pure (free):** install [RetroArch](https://www.retroarch.com),
  then **Online Updater → Core Downloader → "DOSBox-Pure"**. Put your KQ5 folder (with
  `SIERRA.EXE`) on the phone (or zip it), **Load Content** with DOSBox-Pure, and pick
  **`SIERRA.EXE`**. It has an on-screen keyboard + mouse emulation.
- **Magic DOSBox (paid, ~$4):** set the `C:` mount to your KQ5 folder and the run command
  to `SIERRA.EXE`; build a custom on-screen control layout.

## 🎮 Playing

King's Quest V is a **point-and-click** adventure, so the touch controls are cursor-based
(hold the phone in **landscape**):

- **Drag anywhere on the game** — including the black side margins — to move the cursor.
- **Tap** to walk / interact (left-click).
- The **right-click button** (bottom) **cycles the cursor mode**: Walk → Look → Hand → Talk.
- Bottom strip also has a **D-pad** (walk), **Esc**, **OK**, **Skip**, and **⌨** (a full
  keyboard for typing, e.g. save-game names).
- **Save / Restore:** move the cursor to the **very top** of the screen → the **icon bar**
  appears → click the **gear/controls** icon → Save or Restore. (The DOS version has no
  F5/F7 hotkeys — it's all via the icon bar.)

Sound keeps playing even if another app grabs audio (the session mixes instead of cutting
out).

## ☕ Support this port

- ☕ **[Buy me a coffee (Ko-fi)](https://ko-fi.com/dmaynard)**
- 💜 **[GitHub Sponsors](https://github.com/sponsors/dmaynard51)**

## 🙏 Credits & license

- iOS DOSBox: **[dospad](https://github.com/litchie/dospad)** by litchie (GPLv2) — cloned +
  patched at build time.
- Crown app icon and the build script: MIT — see [LICENSE](LICENSE).
- *King's Quest V* and its data are © Sierra On-Line / Activision. This project ships none
  of it; you bring your own legally-owned copy.
