<p align="center">
  <img src=".github/assets/wardlume-banner.svg" alt="Wardlume — a botsitting ward for your Mac" width="100%">
</p>

<p align="center">
  <a href="https://github.com/arpitagarwal1301/wardlume/releases/latest"><img src="https://img.shields.io/github/v/release/arpitagarwal1301/wardlume?style=flat-square&label=download" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-macOS%2026.5+-lightgrey.svg?style=flat-square" alt="Platform: macOS 26.5+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-blue?style=flat-square" alt="License: proprietary"></a>
</p>

> Cast a watching ward over your Mac. See your AI agents work. Intruders can't.

**🌐 [wardlume.shipronin.com](https://wardlume.shipronin.com)**: [Download](https://wardlume.shipronin.com/download) · [Docs](https://wardlume.shipronin.com/docs) · [Support](https://wardlume.shipronin.com/support)

**Wardlume** is a macOS menu-bar app for **botsitting** — leaving your AI coding agents (Claude Code, Cursor, …) running while you step away. It locks the keyboard, mouse, and trackpad behind a see-through shield, so the screen stays fully visible — anyone in the room can watch the agent work — but nothing can be touched. Unlock instantly with Touch ID. **No screen recording needed.**

## Features

- 🛡️ **Clear glass ward (default)** — a see-through "Input locked" screen over your live desktop, on every monitor. The screen stays readable while input is hard-locked at the macOS event-tap level, and it needs **no Screen Recording**: macOS draws your desktop beneath it, Wardlume never reads a pixel.
- 💧 **Live glass (optional)** — an animated Metal refraction over the live desktop. Pick it in **Settings → Overview → Ward look** or the menu bar; it asks for Screen Recording only then. On battery at 15% or below it switches to Clear glass by itself to save power (adjustable, or off).
- 🧭 **Guided setup** — a first-launch wizard walks you through the two required permissions and two optional ones (request → grant → verified live), powered by [PermissionPilot](https://github.com/arpitagarwal1301/PermissionPilot), our open-source permissions-onboarding SDK for Mac apps.
- 👆 **Touch ID unlock** — rest your finger or press your unlock shortcut; falls back to your password.
- ⌚ **Apple Watch unlock** — tap the Mac, then double-press your watch's side button. Built-in setup steps and a "Send test to watch" check are in **Settings → Lock & unlock**.
- ⌨️ **Configurable hotkeys** — remap the activate and unlock shortcuts, with an optional no-auth emergency-exit key.
- 📷 **Intruder photo (once you allow the camera)** — a photo of anyone who keeps touching your locked Mac or keeps trying wrong passwords or fingers, with the camera light on. A small note on the ward says so, and they see their own photo. Photos stay on your Mac and auto-delete after 30 days.
- 🎭 **Bait-and-switch reactions** — a wrong touch springs a reaction image and sound. Ships with **Silent Professional**, **Wizard**, and **Grumpy Old Man** packs, or drop in your own cover image, reaction image, and audio.
- ☕ **Keeps your Mac awake** — while the ward is up, the display and system won't idle-sleep, so the ward holds and your agents keep running. On by default; toggle it in **Settings → Automation**.
- 🎙️ **Guards against voice control** — if Siri opens while the ward is up, the macOS lock screen takes over. Apps that listen, like ChatGPT's Skydive, hear only silence until you unlock, and macOS shows a red microphone icon. This also mutes you on calls. Turn it off in **Settings → Automation → Block voice apps while locked**.
- ⏱️ **Auto-ward when idle** — optionally casts the ward after 1–15 minutes without keyboard or mouse input, with a 10-second countdown you cancel by moving the mouse. It waits during calls. Off by default.
- 🚀 **Launch at login** — starts quietly in the menu bar when you log in, so it's always ready. On by default; toggle it in **Settings → Automation**.
- 🖥️ **Multi-display aware** — the ward appears on the display you activate it from. Other monitors stay visible behind an "Input locked" screen (or go black, your choice), and plugging or unplugging a monitor never unlocks it.
- 🔒 **Local-only, and provably so** — the app is sandboxed with **no network entitlement**, so macOS blocks it from the internet. No analytics, no accounts. A separate license helper checks your trial or license, sending only an anonymous ID for your Mac (plus your key when you activate). **Settings → Overview → Privacy & trust** shows this live, and one Terminal command lets you [verify it yourself](PRIVACY.md#verify-it-yourself).
- 🔄 **In-app updates** — signed updates via the open-source [Sparkle](https://sparkle-project.org) updater, whose downloader runs in its own sandbox. Wardlume asks once before checking automatically, and the update dialog lets you turn automatic installs on or off. You can also change both in **Settings → Advanced**.

## Install

Every feature is free during the **free trial** (it needs the internet once, to start). Then buy **Wardlume Pro Lifetime** once, for up to 2 of your Macs, on the [pricing page](https://wardlume.shipronin.com/pricing).

> Wardlume is signed with a verified Apple Developer ID and notarized by Apple, which checks every release for known malware. It opens without security warnings.

### Installer (`.pkg`)

1. Download **`Wardlume-2.0.6.pkg`** from the [latest release](https://github.com/arpitagarwal1301/wardlume/releases/latest).
2. Open it and click through the installer. Wardlume lands in Applications and opens.

### Disk image (`.dmg`)

1. Download `Wardlume-2.0.6.dmg` and open it.
2. Drag **Wardlume** onto **Applications**, then open it from Applications. Wardlume runs only from there, so it can update itself.

> Requires **macOS 26.5 Tahoe or later** on Apple Silicon.

## Usage

1. Launch Wardlume — it lives in your menu bar.
2. Press **⌘⇧L** from anywhere (even while focused in your IDE), or use the menu, to **activate the ward**.
3. Walk away. The screen stays visible under the see-through shield; keyboard, mouse, and trackpad are locked — and your Mac stays awake, so the ward holds and your agents keep running.
4. Return and **rest your finger on Touch ID** — or press **⌘⇧U** — to unlock.

Want a guaranteed way out? Enable the optional **emergency-exit** shortcut in **Settings → Advanced** (off by default).

## Permissions

On first launch a **guided setup** (built on [PermissionPilot](https://github.com/arpitagarwal1301/PermissionPilot)) walks you through the two permissions Wardlume needs, plus two optional ones you can skip:

| Permission | Why |
|---|---|
| **Accessibility** (macOS 27.3 and later: **System & App Protection Override**) | Lock the keyboard, mouse, and trackpad |
| **Input Monitoring** | Detect intrusion attempts |
| **Screen Recording** *(optional)* | Only for the **Live glass** look: render the live desktop through refracting glass (never saved or transmitted). The default Clear glass doesn't need it. |
| **Camera** *(optional)* | Only for **Intruder photo** |

Choose Live glass later and Wardlume explains what Screen Recording is used for before macOS asks; the look switches once the grant takes effect (after one Quit & Reopen). If Screen Recording is ever turned off, the ward simply uses Clear glass and stays locked.

Once Screen Recording is granted, macOS may also ask one time whether Wardlume can **"bypass the system private window picker"** to capture the screen directly. Wardlume triggers this at launch, before any ward is up, so you can click **Allow** right away.

Keeping your Mac awake needs **no permission** — it uses a standard power assertion (the same mechanism as `caffeinate`), held only while the ward is active.

**On macOS 27.3 or later,** setup walks you through it one step at a time: first what macOS is about to show, then how to add Wardlume with **+**. Choose **Override System Protections**, not Choose Apps: with Choose Apps, Wardlume can't block your keyboard and mouse, so it won't cast a ward. Wardlume then reopens by itself, and Input Monitoring comes with it. If you picked Choose Apps, setup shows you how to change it. macOS shows a long red warning; setup answers it line by line, and [the FAQ explains why](#faq).

Clicking **Enable** adds Wardlume to that permission's list in System Settings, so you usually just flip the switch. A small helper floats beside System Settings and shows how to add Wardlume in case it isn't listed (by dragging its icon in, or with **+** on macOS 27.3 and later), and closes itself once the permission is on. The wizard re-checks live as you grant and offers a one-click **Quit & Reopen** for the grants macOS only applies after a relaunch. If a permission goes missing later, the menu bar shows **Finish permissions setup…** to reopen it — and when everything is granted, opening Wardlume lands on **Settings → Overview** instead.

## FAQ

<details>
<summary><b>Does Wardlume take photos of people?</b></summary>

Only if you allow the camera for **Intruder photo**, and then only while your Mac is locked and someone **keeps touching it** (about 10 times in a minute) or **keeps trying to unlock it** (a wrong password or finger 3 times). Never covertly: the camera light always shows, a small note on the ward says so, and it shows them their photo for 5 seconds. The camera is off until then.

Photos stay on your Mac and can't leave it, because the app has no internet access. They're deleted after 30 days by default. See them in **Settings → Intruder photo** after you unlock, where **Open in Finder** shows the folder.
</details>

<details>
<summary><b>Is Wardlume safe? Does it need Screen Recording?</b></summary>

**No, not by default.** The default **Clear glass** ward is a see-through window: macOS draws your desktop beneath it, and Wardlume never captures a pixel. Screen Recording is only for the optional **Live glass** look (a refracting glass), which asks for it only when you pick it. If you do, Wardlume can't send what it sees anywhere:

- **No internet, enforced by macOS.** The app is sandboxed with no network entitlement, so macOS refuses every connection it tries. Updates are fetched by Sparkle's separate open-source downloader, and your license is checked by a separate license helper; each has its own sandbox, and neither can see your screen.
- **Captures only while a Live glass ward is up.** Frames go straight to the GPU to draw the glass and are never saved or recorded. macOS's recording indicator shows exactly when capture is on.
- **Check it yourself.** Settings → Overview → **Privacy & trust** shows these facts live, or run `codesign -d --entitlements - /Applications/Wardlume.app` and look for the missing `network.client`. See [Privacy → Verify it yourself](PRIVACY.md#verify-it-yourself), including how to confirm it with LuLu or Little Snitch.
</details>

<details>
<summary><b>Why does macOS 27.3 show a big red warning during setup?</b></summary>

Blocking the keyboard and mouse needs **System & App Protection Override**. macOS has one warning for every app that needs it, and it lists everything such an app *could* do, not what Wardlume does:

- **Your keyboard and mouse** are used only to block them, while the ward is up. What you type is never recorded.
- **Your photos, messages, and browsing history** are left alone. Wardlume only opens a picture or sound you choose for it yourself, and has no code that controls other apps.
- **The app has no internet access,** and macOS enforces that. Only the separate license helper and updater go online, and neither has this permission.

To take the permission back, select Wardlume in that list and click **−**. The ward then won't start.
</details>

<details>
<summary><b>Is my screen hidden while warded?</b></summary>

No, and that's the point. The screen stays visible so anyone nearby can watch your agent work. Only **input** is locked. If you'd rather other monitors go dark, choose **Settings → Displays & gestures → Other monitors → Black out**.
</details>

<details>
<summary><b>What if I get stuck?</b></summary>

You always have a way out: **Touch ID / your unlock shortcut**, your **Apple Watch**, or **⌘⌥Esc → Force Quit Wardlume** (macOS reserves that shortcut, so no app can block it). You can also enable an emergency-exit key. See the [Safety guide](SAFETY.md).
</details>

<details>
<summary><b>Does it work with Claude Code, Codex, Cursor, …?</b></summary>

Yes. Wardlume doesn't care what's running. It locks input for the whole Mac while every app keeps working on screen, so any agent, build, render, or download carries on.
</details>

<details>
<summary><b>Apple Watch unlock isn't working</b></summary>

Open **Settings → Lock & unlock → Unlock with Apple Watch** and follow the setup steps. In short: your watch has to be signed in to the same Apple Account, have a passcode, be on your wrist and unlocked, and be enabled in **System Settings → Touch ID & Password**. Then press **Send test to watch**.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>

First turn off **Settings → Automation → Launch at login** (or remove Wardlume in System Settings → General → Login Items). Then quit Wardlume and drag it from Applications to the Trash.
</details>

<details>
<summary><b>How much does it cost?</b></summary>

Every feature is free during the free trial. Then **Wardlume Pro Lifetime** is one payment for up to 2 of your Macs, with every update included; see [Pricing](https://wardlume.shipronin.com/pricing). Wardlume doesn't offer refunds, so please try it first. Macs that update from 1.x in the first 90 days after 2.0 get Pro free as Founders (while places last). See [Terms](TERMS.md) and the [Refund Policy](REFUNDS.md).
</details>

## Support

- 📘 **Docs & troubleshooting:** [wardlume.shipronin.com/support](https://wardlume.shipronin.com/support).
- 🐛 **Found a bug or have an idea?** [Open an issue](https://github.com/arpitagarwal1301/wardlume/issues/new/choose).
- 💬 **Questions:** [Discussions](https://github.com/arpitagarwal1301/wardlume/discussions).

## More

- [Safety guide](SAFETY.md) — every way out, and what the ward blocks
- [Changelog](CHANGELOG.md) — what's new in each version
- [PermissionPilot](https://github.com/arpitagarwal1301/PermissionPilot) — the zero-dependency SwiftUI permissions/onboarding SDK behind Wardlume's setup wizard (also ours, MIT)
- [Privacy](PRIVACY.md) · [Terms](TERMS.md)
- [License](LICENSE) — proprietary from 2.0, under the [Terms](TERMS.md); 1.x copies stay PolyForm Noncommercial 1.0.0

---

Built with 🪄 by Arpit Agarwal. Inspired by every Mac running AI agents at coffee shops worldwide.
