# OTA Blocker Profile

A configuration profile to stop an iPhone from offering / downloading iOS updates (OTA), for example to stay on iOS 27.0 while waiting for a jailbreak.

## ⚠️ Read this first

There are two methods, and they are not equally reliable:

1. **Proven method (recommended): the tvOS beta profile signed by Apple.**
   This is the method the jailbreak community has used for years: the profile points the update catalog to tvOS, the iPhone finds no compatible iOS update and shows "iOS is up to date". The current version is the **tvOS 26 profile** (confirmed working again in June 2026, page updated December 6, 2026).
   - Install link (open it **in Safari on the iPhone**): https://betaprofiles.dev/install/block-ota/
   - Direct profile link: https://betaprofiles.dev/dl/block-ota/noota-26.mobileconfig
   - This profile is **signed by Apple** and its own text says "Apple Confidential Profile. Do not distribute." with Apple copyright, so it is **not hosted / redistributed in this repo** — only linked. It cannot be created or re-signed by anyone else. It **expires** (`RemovalDate` 2027-05-20 in the current file): once expired, iOS starts checking for updates again and you need to install the next profile.
   - After installing and restarting, check **Settings → General → Software Update**: it should say "iOS is up to date" even if a newer version exists.

## Can we copy the tvOS method ourselves? (investigated)

Short answer: **no, not unsigned — and there is no DNS to copy.** The tvOS profile does not use DNS at all. We inspected the current file directly (`noota-26.mobileconfig` from betaprofiles.dev): it is a CMS-signed profile, "tvOS 26 Beta Software Profile", identifier `com.apple.tvos.developersoftware`, organization Apple Inc., reboot suggested, `RemovalDate` 2027-05-20. Its only payload is `com.apple.defaults.managed`, which writes managed preferences:

- `.GlobalPreferences`: `SeedGroup = PublicBeta`
- `com.apple.seeding`: `SeedProgram = AppleSeed`
- `com.apple.appleseed.FeedbackAssistant`: `SBIconVisibility`
- `com.apple.MobileAsset`: `MobileAssetAssetAudience = 0fded8f8-415e-4dd2-8924-02fd0fcd4f74`, `MobileAssetSUAllowOSVersionChange`, `MobileAssetSUAllowSameVersionFullReplacement`, and four catalog URLs — `MobileAssetServerURL-…SoftwareUpdate`, `…MobileSoftwareUpdate.UpdateBrain`, `…RecoveryOSUpdate`, `…RecoveryOSUpdateBrain` — all set to `https://mesu.apple.com/assets/tvOS26DeveloperSeed`.

The iPhone then queries the tvOS catalog, finds no compatible iOS update, and honestly reports "iOS is up to date" instead of failing to connect. The signing certificate in the file is the **AppleCare Profile Signing Certificate** (Apple Inc., Configuration Profiles), chained to Apple Application Integration 2 CA / Apple Root CA.

The catch is the signature: iOS only honours `com.apple.defaults.managed` from a profile **signed by Apple** (the tvOS profiles are signed with an AppleCare certificate). An unsigned copy of the exact same structure is expected to be ignored — the payload that does all the work simply does not apply. Forging Apple's signature is not possible. A DNS-blocking profile can never show "iOS is up to date" either: it only breaks the connection, so Software Update spins / errors instead of completing a check (tested on iOS 27.0).

For reference only, this repo also contains `OTA-Blocker-tvOS.mobileconfig`: an unsigned copy of that structure (own identifiers, not claiming to be Apple). **Do not try to install it: it is invalid on iOS.** Tested on iOS 27.0 on 2026-12-20, iOS refuses it with an "invalid profile" error, because the `com.apple.defaults.managed` payload is only accepted from a profile signed by Apple. The plist itself is well-formed (valid XML, payload UUIDs present) — no edit to its keys can fix this, and signing it with a non-Apple certificate does not help either. It is kept in the repo purely as documentation of the inspected structure. The tvOS copy can never install; the installable profiles are the Apple-signed tvOS 26 profile linked above (method 1) and our own DNS profile below (method 2).


2. **Our own DNS profile (`OTA-Blocker.mobileconfig`, installable, unsigned).**
   Like SideInstaller's DNS profile, this uses the `com.apple.dnsSettings.managed` payload, which iOS accepts
   unsigned (with a "Not Signed" warning). SideInstaller points it at a NextDNS resolver whose denylist is
   configured server-side; we have no such resolver, so this profile instead restricts encrypted DNS to only
   the Apple update domains (`mesu`, `gdmf`, `swscan`, `appldnld`, `xp.apple.com` via `SupplementalMatchDomains`)
   and sends those queries to a fast-failing endpoint, so they cannot resolve. All other DNS stays normal.
   - Install page (open **in Safari**): https://mr3242-scripter.github.io/OTA-Blocker-Profile/
   - Direct profile link: https://mr3242-scripter.github.io/OTA-Blocker-Profile/OTA-Blocker.mobileconfig
   - **v1 looped forever** because its endpoint was `https://mesu.apple.com/dns-query` — resolving the DNS
     server itself needed the blocked domain, so every query timed out and Software Update spun endlessly
     (tested on iOS 27.0). **v2/v3** points at this repo's own GitHub Pages address, which answers immediately
     with an HTTP error, so the check fails fast instead of spinning. Tested on iOS 27.0 (2026-12-20):
     Software Update shows "Unable to check for updates" — it will **not** say "iOS is up to date"
     (see below for why no DNS profile can). **No restart is needed for the DNS profile**: it applies
     as soon as it is installed and selected under **Settings → General → VPN & Device Management → DNS**;
     if a check still spins, toggle Airplane Mode once to clear the cached DNS answer.
   - **Proper NXDOMAIN version (SideInstaller-style):** create a free NextDNS configuration, add the five
     domains above to its denylist, then generate its Apple profile at https://apple.nextdns.io/ — that
     resolver answers blocked domains instantly with a proper DNS block response. We cannot ship that
     profile for you because the NextDNS configuration ID is personal to your account.
   - Install only one method at a time: remove the tvOS profile / old DNS profile first. If iOS asks which
     DNS to use, select **OTA Blocker DNS** in **Settings → General → VPN & Device Management → DNS**.

## Can a DNS profile behave like the tvOS profile? (investigated 2026-12-20)

Short answer: **no.** We checked every DNS trick, and none of them can make Software Update say
"iOS is up to date":

- **Redirecting `mesu.apple.com` to the tvOS catalog does not work.** DNS only changes which IP a
  hostname resolves to — it cannot change the URL path or the asset audience. The tvOS profile works
  because it rewrites the catalog URL itself to `https://mesu.apple.com/assets/tvOS26DeveloperSeed`
  plus a tvOS audience UUID. A DNS answer pointing `mesu.apple.com` somewhere else still makes iOS
  request the iOS catalog path, and TLS then requires a certificate valid for `mesu.apple.com`
  (same for `gdmf.apple.com`, the modern Pallas update service), which only Apple can present.
  Pointing the name at another Apple server does not help either: the server routes by hostname,
  so it serves the iOS catalog or an error, never the tvOS one.
- **NXDOMAIN / `0.0.0.0` / a dead DoH endpoint** (what SideInstaller-style NextDNS denylists and our
  fast-fail profile do) all produce the same result: the check cannot complete, so iOS shows
  "Unable to check for updates". That is a *failed* check, not a *successful check with no update*.
- **"iOS is up to date" requires a valid catalog response** saying no update applies to this device.
  Only Apple can serve that response for `mesu`/`gdmf` hostnames, and only the Apple-signed tvOS
  profile can tell iOS to ask a different (tvOS) catalog. That is also why installing it asks for a
  restart, while a DNS profile applies immediately with no restart.

So the two real choices are: **tvOS signed profile** = "iOS is up to date", one restart at install;
**our DNS profile** = no restart, updates blocked, but the check shows an error instead.


## Before installing

1. **Settings → General → Software Update → Automatic Updates**: turn off automatic download and automatic install.
2. If an update is already downloaded: **Settings → General → iPhone Storage**, select the pending iOS update and delete it.
3. If you are enrolled in betas: **Software Update → Beta Updates → Off**.
4. Remove any old tvOS / OTA profile already installed (**Settings → General → VPN & Device Management**): only one profile of this kind at a time.

## How to install

Open the install page **in Safari on the iPhone** and tap the tvOS profile button (method 1) or the green DNS profile button (method 2):

```
https://mr3242-scripter.github.io/OTA-Blocker-Profile/
```

Then go to **Settings → Profile Downloaded → Install** within 8 minutes.

- **tvOS profile (method 1): restart** when iOS asks — it changes managed system preferences
  (the update catalog), which is why iOS says the device needs to restart.
- **DNS profile (method 2): no restart.** Select **OTA Blocker DNS** under
  **Settings → General → VPN & Device Management → DNS** if asked, then check Software Update.
  Toggle Airplane Mode once only if the old cached answer makes the first check spin.

## How to remove the profile

1. **Settings → General → VPN & Device Management**
2. Select the profile (OTA Blocker or OTA Update Blocker), tap **Remove Profile** and enter your passcode.
3. Restart after removing the tvOS profile; the DNS profile stops applying immediately with no restart. Updates work normally again right away — careful, the iPhone may then offer the latest iOS version.

## Notes

- Staying on an old iOS version means no security fixes. That is a deliberate choice, for example while waiting for a jailbreak (iOS 27.0–27.2.1 for the Terminus exploit / Slopamine A12/A13 demo). Do not update to iOS 27.3 if you are targeting that range.
- No secret and no account in this repo's DNS profile; its fast-fail endpoint is this repo's own GitHub Pages site, which only returns an HTTP error and receives no usable DNS data.
