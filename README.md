<div align="center">

# 🛡️ OTA Blocker Profile

### Stay on your iOS. Block the update.

A clean, installable way to stop an iPhone from offering or downloading iOS updates — for example, to remain on **iOS 27.0–27.2.1** while waiting for a jailbreak.

[![Install page](https://img.shields.io/badge/Install-Open%20in%20Safari-0071e3?style=for-the-badge&logo=safari&logoColor=white)](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-248a3d?style=for-the-badge&logo=github&logoColor=white)](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)
[![iOS](https://img.shields.io/badge/iOS-27.0%E2%80%9327.2.1-111111?style=for-the-badge&logo=apple&logoColor=white)](#which-method-should-you-choose)

**No computer · No account · Removable at any time**

`Site v4 design · Updated 20 December 2026`

</div>

---

## Which method should you choose?

|  | ⭐ tvOS profile — recommended | DNS profile |
| --- | --- | --- |
| **Software Update result** | **“iOS is up to date”** | **“Unable to check for updates”** |
| **How it works** | Apple-signed profile points the update catalog to tvOS | Apple update domains are blocked instantly with NextDNS |
| **Restart** | Yes, once during installation | **No restart** |
| **Extra app** | Adds Apple’s **Feedback** app (**Évaluation** in French) — normal, ignore it | None |
| **Signed** | ✅ Signed by Apple | ⚠️ Unsigned — iOS shows “Not Signed” |
| **Hosted here** | No — linked from betaprofiles.dev | Yes — `OTA-Blocker.mobileconfig` |
| **Best for** | Most users | Users who do not want to restart |

> **Install only one method at a time.** Remove any old OTA or DNS profile first.

---

## ⭐ Method 1 — Apple-signed tvOS profile

This is the proven method used by the jailbreak community for years. The profile changes the update catalog your iPhone queries from the iOS catalog to the tvOS catalog. Because that catalog contains no compatible iPhone update, **Settings → General → Software Update** reports:

> **iOS is up to date**

### Install

Open this link **in Safari on your iPhone**:

### [Install the tvOS 26 profile](https://betaprofiles.dev/dl/block-ota/noota-26.mobileconfig)

If the direct button does not work, use the install page:

### [betaprofiles.dev — Block OTA](https://betaprofiles.dev/install/block-ota/)

Then:

1. Tap **Allow** when iOS asks to download the configuration profile.
2. Open **Settings → Profile Downloaded → Install** within 8 minutes.
3. Enter your passcode and confirm.
4. Restart when iOS asks.
5. Open **Settings → General → Software Update** and verify that it says **“iOS is up to date.”**

### Important

- The current profile expires on **20 May 2027**. After that date, install the next available profile.
- It does **not** install another iOS version or Apple TV software.
- It only changes which Apple update catalog the iPhone queries.
- Installing it also adds Apple’s **Feedback** app (**Évaluation** in French). That is normal for this beta profile — you can simply ignore the app.
- The restart is required because iOS reloads managed system preferences during startup.
- This Apple-signed profile says **“Do not distribute.”** It is therefore **linked, not hosted or redistributed in this repository**. Nobody else can create or re-sign it.

---

## Method 2 — NextDNS instant-block profile

Our own unsigned DNS profile is hosted in this repository. It sends only five Apple update domains to NextDNS, where they are blocked immediately:

- `mesu.apple.com`
- `gdmf.apple.com`
- `swscan.apple.com`
- `appldnld.apple.com`
- `xp.apple.com`

All other DNS requests continue to use your normal resolver.

### Install

Open the install page **in Safari on your iPhone**:

### [Open the OTA Blocker install page](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)

Direct profile:

```text
https://mr3242-scripter.github.io/OTA-Blocker-Profile/OTA-Blocker.mobileconfig
```

Then:

1. Tap **Install the DNS profile**.
2. Tap **Allow**.
3. Open **Settings → Profile Downloaded → Install** within 8 minutes.
4. Confirm the **“Not Signed”** warning. This is expected for a homemade profile.
5. If iOS asks which DNS configuration to use, select **OTA Blocker DNS** under **Settings → General → VPN & Device Management → DNS**.
6. Open **Settings → General → Software Update**.

The expected result is:

> **Unable to check for updates**

That error means the update check was blocked. The DNS profile applies immediately and **does not require a restart**. If the first check still spins because of a cached answer, toggle Airplane Mode once and try again.

### NextDNS configuration

The shipped profile uses NextDNS configuration `257b93`, published in this repository at the owner’s request. Anyone installing it uses that configuration’s denylist for the five Apple update domains above.

To use your own NextDNS configuration:

1. Add the five domains to your NextDNS denylist.
2. Edit `OTA-Blocker.mobileconfig`.
3. Change `ServerURL` to:

```text
https://dns.nextdns.io/<your-config-id>
```

No password or account credential is included in the profile.

---

## Before installing

Complete these checks first so an already-downloaded update cannot slip through:

- [ ] **Automatic Updates off** — Settings → General → Software Update → Automatic Updates. Turn off automatic download and automatic install.
- [ ] **Delete any pending update** — Settings → General → iPhone Storage. Select the iOS update and delete it.
- [ ] **Beta Updates off** — Settings → General → Software Update → Beta Updates → Off, if available.
- [ ] **Remove old profiles** — Settings → General → VPN & Device Management. Keep only one OTA-blocking method installed.
- [ ] **Use Safari** — iOS cannot install configuration profiles from WhatsApp, Discord, TikTok, or other in-app browsers.

---

## Why the DNS profile cannot say “iOS is up to date”

“iOS is up to date” is the result of a **successful** update check: Apple’s catalog answered and confirmed that no update applies to the device.

DNS can only change where a hostname points. It cannot change the update-catalog URL or audience, and TLS requires a certificate for Apple’s update hostnames that only Apple can present. A DNS profile can therefore stop the check, but it cannot complete it successfully.

The Apple-signed tvOS profile works differently: it rewrites the catalog address itself. The iPhone asks the tvOS catalog, finds no compatible iPhone update, and correctly reports that iOS is up to date.

---

## About the unsigned tvOS copy in this repository

This repository also contains `OTA-Blocker-tvOS.mobileconfig`, an unsigned structural copy kept only as documentation.

> **Do not install it. iOS will report it as an invalid profile.**

The payload used by the real tvOS profile is accepted only when the profile is signed by Apple. Editing the copy or signing it with a non-Apple certificate cannot make it installable.

The installable options are only:

1. The Apple-signed tvOS profile linked above.
2. The NextDNS profile hosted in this repository.

---

## Remove the profile

1. Open **Settings → General → VPN & Device Management**.
2. Select the profile.
3. Tap **Remove Profile**.
4. Enter your passcode.
5. Restart after removing the tvOS profile. The DNS profile stops immediately without a restart.

After removal, updates work normally again. Your iPhone may immediately offer the latest iOS version, so remove the profile only when you are ready.

---

## Safety notes

- Staying on an older iOS version means missing Apple security fixes. Do this only as a deliberate trade-off, such as preserving a jailbreakable version.
- If you are targeting the iOS 27.0–27.2.1 range, **do not update to iOS 27.3**.
- Never install configuration profiles from sources you do not trust. Review this repository’s DNS profile before installing it.
- This project is not affiliated with Apple Inc. or NextDNS.

---

<div align="center">

### [Open the install page in Safari](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)

Made for staying exactly where you are.

</div>
