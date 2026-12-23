# Wardlume Privacy

**Short version: your data stays on your Mac. The app has no analytics and no accounts, and it can't reach the internet itself. A separate license helper talks to Wardlume's license server, which knows your Mac only by an anonymous ID.**

Wardlume is a local macOS menu-bar app. It doesn't collect your data. To run the trial and your license, a separate license helper sends Wardlume's license server an anonymous ID for your Mac, and, when you activate a key, the key and your Mac's name (see [Network](#network) and [Licenses and purchases](#licenses-and-purchases)).

## What Wardlume accesses, and why

| Capability | Why it's used | Where the data goes |
|---|---|---|
| **Screen Recording** (optional, **not used by default**) | Only for the **Live glass** look: renders the live desktop as a refracted glass shield while the ward is active (via ScreenCaptureKit). With Live glass on, it also takes one 2×2-pixel throwaway capture at launch, so macOS asks for consent before the ward is ever up. The default **Clear glass** look captures nothing: it's a see-through window, and macOS itself draws your desktop beneath it. | On-screen only. Frames go straight to the GPU, are drawn to the overlay in real time, and are never saved, recorded, or transmitted. The app has no internet access (see [Network](#network)). |
| **Camera** (optional) | **Intruder photo:** once you allow the camera, Wardlume takes a photo with your Mac's camera while the ward is up when someone keeps touching the Mac (10 key presses, clicks or movements within a minute), tries a wrong password or finger about 3 times in that minute, or locks Touch ID. Never when the ward is down. macOS always lights the camera indicator while it runs. | Stays on your Mac, inside Wardlume's sandboxed container (not your Pictures folder). Viewable only in Settings after you unlock (a new photo also shows on the ward for 5 seconds unless you turn that off), deleted automatically after 7, 30 or 90 days (your choice), or when you tap **Delete all**. Never uploaded: the app has no internet access. |
| **Accessibility** | Installs the input event tap that locks the keyboard, mouse, and trackpad while the ward is active. | Stays on-device. Input events are blocked, not logged or sent anywhere. |
| **Input Monitoring** | Detects intrusion attempts so the ward can show a reaction. | Stays on-device. Used only to trigger the on-screen reaction. |
| **Idle time** (no permission required) | When *Auto-ward when idle* is on, reads how long it has been since the last keyboard or mouse input (a single number of seconds) and whether another app is keeping the display awake. | Stays on-device. Used only to decide when to show the auto-ward countdown; never logged or sent anywhere. |
| **Battery level** (no permission required) | When *Use Clear glass on low battery* is on (Settings → Overview → Ward look), reads whether the Mac is on battery and its charge percentage, to switch Live glass to Clear glass on low battery. | Stays on-device. Never logged or sent anywhere. |
| **Microphone** (never listens, no permission) | When *Block voice apps while locked* is on (the default, Settings → Automation), makes your microphones silent for apps while the ward is active ("Hey Siri" still hears). It also checks which apps are using audio so auto-ward waits during a call, and checks whether Siri's window is open. | Never hears or records anything. Remembers each microphone's setting on your Mac so it can put it back. |
| **Keep awake** (no permission required) | Holds a power assertion so the display and system don't idle-sleep while the ward is active. Toggle in Settings → Automation. | Nothing is collected. The assertion is a local request to macOS, released when the ward ends. |

## Intruder photos

On by default, but it can't do anything until you allow the camera: in the setup wizard, on the card Wardlume shows once after a ward, or in **Settings → Intruder photo**. Turn it off there or in the menu bar at any time.
- macOS asks for camera access, and you can say no.
- **Limits:** at most one photo every 10 seconds, and 10 per lock.
- **Telling people:** a small note on the ward says "Hands off, or smile for the camera". The camera stays off until it takes a photo. After a photo, the ward shows it for 5 seconds. Some places expect people to be told before they're photographed, so leave this on unless you're sure.
- **Storage:** photos are plain JPEG files in Wardlume's container (`~/Library/Containers/com.agarwal.wardlume.Wardlume/Data/Library/Application Support/Wardlume/IntruderPhotos`), which macOS protects from other apps.
- **Your copies:** **Export…** copies them to a folder you pick.

## Your custom assets

When you add a cover image, reaction image, or sound in Preferences, Wardlume copies that file into its **sandboxed Application Support** directory. The original files you drop are never modified, and your assets are never uploaded anywhere. Removing an asset deletes only Wardlume's in-sandbox copy.

## Settings

Your preferences (active pack, hotkeys, cooldown, etc.) are stored locally in macOS `UserDefaults`, inside Wardlume's sandbox container. They never leave your Mac.

## Network

**The Wardlume app can't reach the internet. macOS enforces this, not just a promise.** Wardlume runs in Apple's App Sandbox *without* a network entitlement, so macOS refuses any connection it tries to make. That's the same app that holds Screen Recording if you turn on Live glass, so your screen has no way out.

**Updates and your license are the only exceptions, and each is handled by a separate helper with its own sandbox.**

**Updates.** Starting with v1.7.4, Wardlume updates itself with [Sparkle](https://sparkle-project.org), the open-source updater most Mac apps use:
- Sparkle's **downloader** runs in its *own* sandbox, with network access and nothing else. It only fetches the update feed (`wardlume.github.io/appcast.xml`) and, once you choose to install, the signed update from Wardlume's public GitHub releases.
- **Nothing about you or your Mac is sent.** It's a plain download of a public file.
- **Every update is signed** with the developer's key and verified before it's installed.
- **Nothing happens until you agree.** Wardlume asks once whether to check for updates automatically, and you can change that any time in **Settings → Advanced → Updates**.

**License.** Starting with v2.0, a second helper, **Wardlume License Helper**, has network access and nothing else. It can reach only two addresses, fixed inside it:
- `license.wardlume.shipronin.com`: Wardlume's own license server. The helper asks it once to start your free trial, about once a week to confirm your trial or license, and when you activate or remove a key. Every request carries an **anonymous ID for this Mac**: a one-way hash of the Mac's hardware ID, which can't be turned back into it. It also says whether this Mac ran Wardlume 1.x, for [Founder licenses](TERMS.md#founder-licenses). Activating a key also sends the **license key** and **your Mac's name** (as set in System Settings → General → Sharing), which the server passes to Dodo Payments so you can tell your Macs apart.
- `wardlume.shipronin.com/license-config.json`: before you have a license, about once a day, it downloads Wardlume's signed license settings (which features are Pro, the Buy page). Nothing about you or your Mac is sent. Founder and Pro licenses don't download it.

The trial needs the internet once, to start. After that, your license works offline for up to **45 days** after its last successful check; past that, the ward won't start until the helper reaches the server again. A license is removed only by a clear answer: the key was refunded, disputed, disabled or deleted. A timeout or a server error never removes it.

Otherwise, your browser opens only when *you* click a link (Privacy, Terms, Support, or Buy).

## Licenses and purchases

- **Your license key is activated once, online**, through the license helper described in [Network](#network). It's then re-checked about once a week, and works offline in between. Your trial or license is kept on your Mac as a small file inside Wardlume's container, signed by the license server for this Mac only, so it can't be edited or copied to another Mac.
- **What the license server stores.** For each Mac: its anonymous ID, when it was first seen, when its trial ends, and whether it has a Founder license. For a Mac with a Pro license, also the license key, its Dodo Payments activation ID, the buyer email Dodo Payments returns for that key, and when Dodo Payments last confirmed it. For each key: the payment it came from, and whether that payment was refunded or disputed. **It doesn't store IP addresses, Mac names or hardware IDs.**
- **Where it runs.** The server runs on [Cloudflare](https://www.cloudflare.com/privacypolicy/) Workers, with its data in Cloudflare's D1 database. Cloudflare sees your IP address to deliver each request and to limit how often one address can call the server; Wardlume's server doesn't keep it.
- **How long it's kept.** As long as Wardlume sells licenses: the record is what stops a reinstall from starting a new trial. If you ask through the [contact page](https://wardlume.shipronin.com/support#contact), we delete your license key and email from it; the anonymous Mac ID and its trial dates stay.
- **Dodo Payments records each activation**: the key, your Mac's name and the time. Wardlume's developer can see these in the Dodo Payments dashboard, to help you move a license or free a Mac's slot.
- **Purchases are handled by Dodo Payments**, Wardlume's reseller (merchant of record). They process your payment details, name, email and country to take the payment, calculate tax, and send your receipt and license key. Wardlume's developer sees your email, country and order, but never your card details. See [Dodo Payments' privacy policy](https://dodopayments.com/legal/privacy-policy).

## Verify it yourself

You don't have to take our word for it. In Terminal, run:

```bash
codesign -d --entitlements - /Applications/Wardlume.app
```

You'll see `com.apple.security.app-sandbox`, `com.apple.security.screen-recording` (present so Live glass *can* be turned on), and `com.apple.security.device.camera` (present so Intruder photo *can* be turned on; macOS still asks you first for both), and **no** `com.apple.security.network.client` or `network.server`. Without those, macOS blocks every connection the app attempts. Settings → Overview → **Privacy & trust** reads the same entitlements live and shows the result.

To check the updater too:

```bash
codesign -d --entitlements - /Applications/Wardlume.app/Contents/Frameworks/Sparkle.framework/Versions/B/XPCServices/Downloader.xpc
```

It shows only `app-sandbox` and `network.client`. The license helper shows the same:

```bash
codesign -d --entitlements - /Applications/Wardlume.app/Contents/XPCServices/WardlumeLicenseHelper.xpc
```

A network monitor such as **[LuLu](https://objective-see.org/products/lulu.html)** (free, open source) or **Little Snitch** will confirm this in practice:
- Wardlume itself never connects.
- Sparkle's downloader appears only when it checks for or downloads an update.
- Wardlume License Helper appears only at first launch (to start the trial), when you activate or remove a key, for the weekly check, and once a day before you have a license.
- Little Snitch also shows Wardlume's built-in network policy, which explains each of those connections.

## This website

The website (wardlume.shipronin.com) counts visits with [GoatCounter](https://www.goatcounter.com), a privacy-friendly service run from Ireland. It sets **no cookies** and stores **no IP address** or other personal identifier. It records, in aggregate: which page was opened, the site you came from, your browser and screen size, your country, clicks on buttons such as Download and Buy, whether the demo was tried, and which sections of the home page were reached. This helps decide what to improve. The Wardlume app sends nothing to it.

To leave yourself out, open any page with `#toggle-goatcounter` at the end of the address, or use an ad blocker.

## Contact

Questions? Open an issue at <https://github.com/arpitagarwal1301/wardlume/issues>.
