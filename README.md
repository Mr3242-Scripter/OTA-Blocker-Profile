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

For reference only, this repo also contains `OTA-Blocker-tvOS.mobileconfig`: an unsigned copy of that structure (own identifiers, not claiming to be Apple). **Do not try to install it: it is invalid on iOS.** Tested on iOS 27.0 on 2026-12-20, iOS refuses it with an "invalid profile" error, because the `com.apple.defaults.managed` payload is only accepted from a profile signed by Apple. The plist itself is well-formed (valid XML, payload UUIDs present) — no edit to its keys can fix this, and signing it with a non-Apple certificate does not help either. It is kept in the repo purely as documentation of the inspected structure. The only installable profile is the Apple-signed tvOS 26 profile linked above (method 1), installed from the install page in Safari.


## Before installing

1. **Settings → General → Software Update → Automatic Updates**: turn off automatic download and automatic install.
2. If an update is already downloaded: **Settings → General → iPhone Storage**, select the pending iOS update and delete it.
3. If you are enrolled in betas: **Software Update → Beta Updates → Off**.
4. Remove any old tvOS / OTA profile already installed (**Settings → General → VPN & Device Management**): only one profile of this kind at a time.

## How to install

Open the install page **in Safari on the iPhone** and tap the tvOS profile button:

```
https://mr3242-scripter.github.io/OTA-Blocker-Profile/
```

Then go to **Settings → Profile Downloaded → Install** within 8 minutes, and restart.

## How to remove the profile

1. **Settings → General → VPN & Device Management**
2. Select the profile (OTA Blocker or OTA Update Blocker), tap **Remove Profile** and enter your passcode.
3. Restart. Updates work normally again right away — careful, the iPhone may then offer the latest iOS version.

## Notes

- Staying on an old iOS version means no security fixes. That is a deliberate choice, for example while waiting for a jailbreak (iOS 27.0–27.2.1 for the Terminus exploit / Slopamine A12/A13 demo). Do not update to iOS 27.3 if you are targeting that range.
- No secret, no account and no third-party server in this repo's profile.
