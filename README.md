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

The catch is the signature: iOS only honours `com.apple.defaults.managed` from a profile **signed by Apple** (the tvOS profiles are signed with an AppleCare certificate). An unsigned copy of the exact same structure is expected to be ignored — the payload that does all the work simply does not apply. Forging Apple's signature is not possible. That is also why the DNS profile below can never show "iOS is up to date": it only breaks the connection, so Software Update spins / errors instead of completing a check.

For completeness this repo now also contains `OTA-Blocker-tvOS-Copy.mobileconfig`: an unsigned copy of that structure (own identifiers, not claiming to be Apple), installable from the same install page. Expect it to do nothing; if Software Update says "iOS is up to date" with it installed and a newer iOS exists, it worked on your version — otherwise remove it and use method 1. Do not install it together with the DNS profile or a real tvOS profile: test one at a time.

2. **Experimental DNS profile included in this repo: `OTA-Blocker.mobileconfig`**
   An encrypted DNS profile (like the one from SideInstaller) that only covers Apple's update domains (`mesu.apple.com`, `gdmf.apple.com`, `swscan.apple.com`, `appldnld.apple.com`, `xp.apple.com`) and sends them to a DNS-over-HTTPS endpoint that does not answer as a DNS server, so they fail to resolve. The rest of your traffic is untouched.
   - **Tested on a real iPhone (iOS 27.0):** Software Update keeps spinning / loading and never says "iOS is up to date" — that is the fail-closed behaviour of breaking the connection, not a completed check. It does block the update check, but the tvOS method above is the only one that gives the clean "up to date" screen.
   - `AllowFailover` is set to `false` (iOS 26+) so iOS should not fall back to normal DNS for those domains when the endpoint fails.
   - It installs no VPN, no certificate and no MDM. It is unsigned (iOS will show "Not Signed", which is normal for a homemade profile).

## Before installing (both methods)

1. **Settings → General → Software Update → Automatic Updates**: turn off automatic download and automatic install.
2. If an update is already downloaded: **Settings → General → iPhone Storage**, select the pending iOS update and delete it.
3. If you are enrolled in betas: **Software Update → Beta Updates → Off**.
4. Remove any old tvOS / OTA profile already installed (**Settings → General → VPN & Device Management**): only one profile of this kind at a time.

## How to install the DNS profile from this repo

> ⚠️ Do **not** use the `raw.githubusercontent.com` link: GitHub serves it as `text/plain`, so Safari just displays the profile as text and tapping it does nothing. Use the install page below instead.

1. On the iPhone, open the install page **in Safari** and tap **Install the DNS profile**:

   ```
   https://mr3242-scripter.github.io/OTA-Blocker-Profile/
   ```

   Direct profile link (same site): `https://mr3242-scripter.github.io/OTA-Blocker-Profile/OTA-Blocker.mobileconfig`

   Fallback download (release asset, then open it from the Files app): `https://github.com/Mr3242-Scripter/OTA-Blocker-Profile/releases/download/v1.0/OTA-Blocker.mobileconfig`
2. Allow the profile download when iOS asks.
3. Go to **Settings → Profile Downloaded → Install**, enter your passcode and confirm. iOS will warn that the profile is not signed — that is expected for this homemade profile.
4. Restart the iPhone.
5. Verify in **Settings → General → Software Update**. If a newer update still shows up, this profile is not enough on your device: install the tvOS profile from method 1 instead.

## How to remove the profile

1. **Settings → General → VPN & Device Management**
2. Select the profile (OTA Blocker or OTA Update Blocker), tap **Remove Profile** and enter your passcode.
3. Restart. Updates work normally again right away — careful, the iPhone may then offer the latest iOS version.

## Notes

- Staying on an old iOS version means no security fixes. That is a deliberate choice, for example while waiting for a jailbreak (iOS 27.0–27.2.1 for the Terminus exploit / Slopamine A12/A13 demo). Do not update to iOS 27.3 if you are targeting that range.
- No secret, no account and no third-party server in this repo's profile: just the 5 domains listed above.
