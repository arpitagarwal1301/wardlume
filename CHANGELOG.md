# Changelog

Download the latest version from the [website](https://wardlume.shipronin.com/download). Wardlume updates itself.

## v2.0.7 — Works on macOS 15 and later · 2026-12-29
- 💻 **Wardlume now runs on macOS 15 Sequoia and later**, on Apple Silicon. Earlier versions needed macOS 26.5, so older macOS 26 versions work now too.
- ⌚ **Clearer when macOS turns your Apple Watch down.** macOS sometimes wants your password before the watch can unlock again. The lock screen then stops offering the watch, and a card tells you what to do after you unlock.
- 🧭 **Apple Watch settings are easier to follow**, with one clear next step at a time.
- 📦 **The installer (.pkg) checks your Mac first**, so it won't install on a Mac that can't run Wardlume.

## v2.0.6 — Unlocking always works · 2026-12-24
- 🔓 **Unlocking always works.** If another app's dialog covers the Touch ID or password prompt, Wardlume moves it aside and puts your typing in the right place. The dialog stays open for later. If it can't be moved, the macOS lock screen takes over.
- 🔑 **Fixed: Use Password.** It closed the prompt and left your Mac locked. Now it asks for your password.
- 📷 **Intruder photo is on by default and catches more.** It starts once you allow the camera, and Wardlume asks once after you unlock. If you turned it off before, it stays off. It now also takes a photo when someone keeps touching your locked Mac (about 10 times in a minute) or enters a wrong password or finger 3 times.
- 😄 **"Gotcha!"** Intruders see their own photo on the ward for 5 seconds. The big notice at the top is now a small one: "Hands off, or smile for the camera". Turn both off in **Settings → Intruder photo → Tell people about the camera**.
- 🎙️ **Guards against voice control.** If Siri opens while your Mac is locked, the macOS lock screen takes over. Apps that listen, like ChatGPT's Skydive, hear only silence until you unlock. This also mutes you on calls, and macOS shows a red microphone icon. Turn it off in **Settings → Automation → Block voice apps while locked**.
- 📞 **Auto-ward waits during calls.**
- 🛑 **Quit and Deactivate** now ask for Touch ID or your password while your Mac is locked.
- ✂️ **Settings are quicker to read**, with clearer, shorter text on every page.

## v2.0.5 — Updates you'll notice · 2026-12-23
- 🔵 **A clear sign when there's an update.** A blue dot appears on the menu bar icon, with **Update to…** at the top of its menu, and both stay until you've updated. A small card also tells you once per version. Before, the update window could open behind your other apps.
- ⏱️ **Checks every 6 hours** instead of once a day. A check that comes due while Wardlume is locked now runs right after you unlock; it used to be skipped until the next day.
- ↻ **Installing updates automatically?** Wardlume now offers a **Restart** as soon as the update is ready, so you don't have to quit it yourself.
- 👋 **New installs:** setup now ends by asking whether to check for updates automatically. Your choice stays in **Settings → Advanced → Updates**.

## v2.0.4 — The lock on every monitor · 2026-12-23
- 🖥️ **Every monitor shows "Input locked".** With Live glass, a character pack or your own cover image, other monitors looked unlocked until someone touched them. They now show the see-through lock for the whole ward. Prefer them dark? Choose **Settings → Displays & gestures → Other monitors → Black out**.
- ⏱️ **Fixed: auto-ward right after unlocking.** Time spent locked no longer counts as idle time, so the countdown starts only after your full idle time has passed since you unlocked.
- 🛡️ **A calmer lock screen.** "Input locked" now has a simple white shield, so the Wardlume icon appears only once, in the corner.

## v2.0.3 — Light theme and accent colors · 2026-12-17
- 🎨 **Light and dark themes.** The new **Settings → Appearance** page has **Match System**, **Light** and **Dark**. Match System is the default, so if your Mac is in Light mode, Settings is now light too. Wardlume's prompts, permission setup and update windows follow your choice; the ward itself stays dark.
- 🟣 **Pick an accent color:** Teal, Blue, Violet or Graphite.
- 👓 **Easier to read.** Small text and button labels have more contrast, and switches line up on the right.
- 🔐 **Fixed:** on macOS 27.3, setup for Screen Recording and Input Monitoring asked you to drag Wardlume into the list, which macOS no longer allows. It now points to the **+** button.

## v2.0.2 — Ready for macOS 27.3 · 2026-12-17
- 🔐 **Setup matches macOS 27.3.** Apple renamed the Accessibility permission to **System & App Protection Override** and changed how you allow it. Setup now goes one step at a time, tells you about Apple's red warning before it appears, and answers it line by line. Wardlume reopens by itself when you're done. Input Monitoring comes with it, so there's one permission to allow instead of two.
- 🛟 **Fixed: a ward that didn't block input.** On macOS 27.3, choosing **Choose Apps** instead of **Override System Protections** let the ward appear without locking the keyboard and mouse. Wardlume now refuses to cast that ward and shows how to fix the permission.
- ⌨️ **Fixed:** clicking the floating setup helper stopped your typing until you closed it.
- ✅ **Already set up?** If you allowed Wardlume before updating to macOS 27.3, there's nothing to do.

## v2.0.1 — Notarized, and a 7-day trial · 2026-12-12
- ✅ **Notarized by Apple.** Wardlume is signed with a verified Apple Developer ID and notarized, so it opens without security warnings. No more Open Anyway.
- 📦 **Easier install.** The disk image shows "Drag Wardlume to Applications", and Wardlume runs only from Applications, so updates and Launch at login always work. The installer (.pkg) is still the quickest way.
- ⏳ **The free trial is now 7 days**, with every feature. Settings shows the time left in days and hours, and Wardlume reminds you 2 days and 1 day before it ends.
- 💬 **Help & Support** is one click away, in the menu bar and at the bottom of Settings.
- 🔒 **The lock screen** shows "Press ⌘⇧U to unlock" straight away, with a quieter Wardlume mark in the corner.
- 🪟 **Settings and prompts follow you** to the Space you're on, even over a full-screen app.
- 🐛 **Fixed:** the menu bar's Auto-ward and Ward look submenus could appear greyed out.
- 🍺 **Homebrew is retired.** Install from the website instead.
- ↻ **On an earlier version?** Install 2.0.1 from the website; macOS asks for Wardlume's permissions once more.

## v2.0.0 — Wardlume Pro · 2026-12-11
- 🪙 **Wardlume is now paid.** Every feature is free for **48 hours**, then **Pro Lifetime** is a one-time purchase for up to **2 Macs**, with every update included. No subscription. The current price is always on the pricing page.
- 🌱 **Founders keep Pro free.** If you used Wardlume 1.x and update within 90 days of 2.0, Pro is yours free on that Mac, automatically, while places last.
- 🔑 **The license lives in Settings → License.** Paste the key from your purchase email; activating needs the internet once, then Wardlume works offline for up to 45 days between checks. Moving to another Mac is one click: **Remove from This Mac**, then enter the key there.
- 🔒 **The app still has no internet access.** A separate sandboxed helper talks to the license server, and only with an anonymous ID for this Mac, your key and the Mac name when you activate. The license is a signed file, not a Keychain item.
- 💗 **The "Support Wardlume" sponsor button is gone**, with our thanks.

## v1.9.0 — Clear glass: no screen recording needed · 2026-10-12
- 🪟 **Clear glass is the new default look.** The ward is the see-through "Input locked" screen, up the whole time, so your agents stay visible behind it. It needs **no Screen Recording**: macOS draws your desktop beneath it and Wardlume never captures a pixel.
- 🔐 **Setup asks for two permissions now**, Accessibility and Input Monitoring. Screen Recording and Camera are optional and can be skipped.
- 💧 **Live glass is optional.** The refracting glass is one click away in **Settings → Overview → Ward look** or the menu bar's **Ward look** menu. Wardlume explains what Screen Recording is used for before macOS asks, and switches only once the permission is on. Already using it? Nothing changes.
- ⌚ **On Clear glass, a touch just asks your Apple Watch** (and the unlock hint flashes). The locked screen is already showing, so it doesn't pop up again.
- 🖥️ **Every monitor shows "Input locked"** on Clear glass when other monitors are set to Show as-is.
- 🔋 **Clear glass on low battery.** Live glass costs more battery, so on battery at 15% or below (your choice: 10–25%) the ward switches to Clear glass, even while locked, and back when you plug in. On by default; turn it off in **Ward look**.
- 🛟 **Safer if Screen Recording is turned off.** A Live glass ward now switches to Clear glass and **stays locked**, instead of ending the ward. You're told why after you unlock.
- 🔋 **Less work in the background.** Character packs (Wizard, Grumpy Old Man) no longer run a screen capture behind their picture.

## v1.8.0 — Intruder photo · 2026-10-03
- 📷 **Intruder photo (optional, off by default).** When someone fails to unlock while warded (wrong Touch ID or password), Wardlume takes one photo with your Mac's camera. Cancelling never triggers it, and the camera light always shows.
- 🔒 **Photos stay on this Mac**, inside Wardlume's private folder, and are deleted after 7, 30, or 90 days (or when you choose). Wardlume still has no internet access, so they can't leave your Mac.
- 🪧 **A clear notice on the ward**, "Failed unlocks are photographed", warns anyone at your desk. You can turn it off.
- 🔔 **After you unlock**, a card tells you how many failed attempts were photographed, with **View Photos**.
- 🗂️ **New Settings → Intruder photo** with the switch, a **Take Test Photo** check, the photos, **Open in Finder**, **Export…**, and **Delete All**.
- 🎛️ **Turn it on or off anywhere:** the menu bar, the optional Camera row in setup, or **Overview → Permissions**, which also links to System Settings to remove camera access entirely. The switch can't be changed while warded.

## v1.7.4 — Privacy you can verify, and in-app updates · 2026-10-02
- 🛡️ **New Settings → Privacy & security.** Live facts read from the app itself: **Internet access: blocked by macOS**, screen capture only while warded, nothing ever saved. A **Privacy** button on Overview takes you there.
- 🔍 **Verify it yourself.** One Terminal command shows that Wardlume has no network entitlement, so macOS refuses any connection it tries. LuLu and Little Snitch confirm it too.
- 🔄 **In-app updates.** Updates install from inside Wardlume, signed and checked before install, through a separate sandboxed downloader. Wardlume asks once before checking automatically. Manage it in **Settings → Advanced → Updates**.
- ⚠️ **Clear update errors.** If a check fails, you'll see why: offline, server unreachable, or a server error, with a website download as the fallback.
- 💗 **Sponsor Wardlume** in the menu bar menu.
- ⬆️ **This is the last manual update.** From here on, new versions arrive in the app.

## v1.7.3 — Easier permission setup · 2026-09-29
- 🧲 **Dragging Wardlume into System Settings works.** The icon in the setup helper now drops into the permission list like it does from Finder.
- 🪟 **One helper that stays put.** A single floating guide sits beside System Settings instead of a new popup for every permission, and closes itself once the permission is on.
- ✅ **Wardlume is added to the list for you.** Usually you just flip the switch.
- 🔔 **No leftover macOS alert** after granting Screen Recording.
- 📂 **Reveal in Finder** reuses its window instead of opening a new one on every click.
- 🔗 **Check for Updates, Privacy, and Terms** open the new download home directly.

## v1.7.2 — Cleaner Settings and menu · 2026-09-27
- 🧭 **Settings reorganized:** Overview · Lock & unlock · Automation · Displays & gestures · Intruder reactions · Advanced.
- 🔢 **"How Wardlume works"** on Overview: Lock → Step away → Unlock, with your own shortcuts.
- ✏️ **Clearer shortcut editing:** edit and reset buttons with tooltips.
- ⚠️ Emergency exit and **Reset all** now live in **Advanced**.
- 📋 **Menu bar:** shows your own activate shortcut, has a quick Auto-ward toggle and **Check for Updates…**, and only shows permissions setup when something's missing.

## v1.7.1 — New download home · 2026-09-27
- Wardlume now lives at **[wardlume](https://github.com/arpitagarwal1301/wardlume)**. **Check updates**, **Privacy**, and **Terms** in the app point here.
- No other changes. Your settings and permissions carry over.

## v1.7.0 — Apple Watch unlock · 2026-09-26
- ⌚ **Tap to unlock with Apple Watch.** Tap any key or the trackpad while warded, then double-press your watch's side button.
- 🔐 **The unlock shortcut accepts your watch too:** Touch ID, Apple Watch, or password.
- 🧭 **Apple Watch card in Settings → Overview**, with status, setup steps, and **Send test to watch**. Requests name your Mac.

## v1.6.0 — Launch at login & auto-ward when idle · 2026-09-26
- 🚀 **Launch at login:** starts quietly in the menu bar. On by default, and your choice is respected if you turn it off.
- ⏱️ **Auto-ward when idle:** casts the ward after 1–15 minutes without input, after a 10-second cancelable countdown. Off by default.

## v1.5.0 — Multi-monitor ward & security fixes · 2026-09-26
- 🖥️ The ward appears on the **display you activate it from**. Other monitors stay visible but locked, or can be blacked out.
- 🔌 **Security:** unplugging a monitor no longer unlocks your Mac.
- ⚙️ **Security:** Settings can no longer be clicked through the ward.
- ✋ Trackpad gestures (Mission Control, Spaces, Launchpad) are now really blocked, and the ward follows Space switches.

## v1.4.0 — Keep Mac awake while warded · 2026-09-26
- ☕ **Keep Mac awake:** the display and system don't idle-sleep while warded. On by default.
- 🪟 **Fixed:** the one-time screen-capture prompt no longer hides behind the ward.

## v1.3.0 — Seamless permissions & first-launch onboarding · 2026-07-02
- 🧭 **Guided setup** for all three permissions in one window, powered by [PermissionPilot](https://github.com/arpitagarwal1301/PermissionPilot).
- Opening Wardlume now shows setup (if something's missing) or Settings → Overview.
- **Permissions Setup…** in the menu bar re-runs the wizard at any time.

## v1.2.0 — Settings revamp, configurable hotkeys & emergency exit · 2026-06-21
- New dark **Settings** window: Overview · Pack & assets · Shortcuts · Behavior.
- **Configurable** activate and unlock shortcuts.
- Optional **emergency-exit** key (off by default).
- Wizard and Grumpy Old Man reaction packs are back.
- Includes the v1.1.0 hardening: ward watchdog, a locked menu bar, black-out of other displays, sleep/wake safety, and blocking of media keys.

## v1.0.1 — Global activation hotkey + polish · 2026-05-29
- **⌘⇧L works from anywhere**, even while you're focused in another app.
- Quick pack switching from the menu bar, and an on-screen unlock hint.

## v1.0.0 — First public release · 2026-05-28
- Animated glass ward over the live desktop, input lock, and Touch ID unlock.
- Reaction packs (Silent Professional, Grumpy Old Man, Wizard) and custom image and sound slots.
