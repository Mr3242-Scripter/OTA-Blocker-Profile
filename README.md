<div align="center">

<img src="https://img.shields.io/badge/%F0%9F%9B%A1%EF%B8%8F-OTA%20Blocker%20Profile-5e5ce6?style=for-the-badge" alt="OTA Blocker Profile">

# Stay on your iOS. Block the update.

**Two installable configuration profiles that stop your iPhone from offering,
downloading, or installing iOS updates** — for example to remain on
**iOS 27.0–27.2.1** while waiting for a jailbreak.

[![Install in Safari](https://img.shields.io/badge/Install-Open%20in%20Safari-0071e3?style=for-the-badge&logo=safari&logoColor=white)](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)
[![Install page](https://img.shields.io/badge/GitHub%20Pages-Live-248a3d?style=for-the-badge&logo=github&logoColor=white)](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)
[![iOS](https://img.shields.io/badge/iOS-27.0%E2%80%9327.2.1-111111?style=for-the-badge&logo=apple&logoColor=white)](#choose-your-method)

**No computer · No account · Installs in under a minute · Removable at any time**

[Install page](https://mr3242-scripter.github.io/OTA-Blocker-Profile/) ·
[Choose your method](#choose-your-method) ·
[Before you install](#before-you-install) ·
[FAQ](#frequently-asked-questions) ·
[Remove the profile](#remove-the-profile)

</div>

---

## Choose your method

Both methods block the update. They differ in what **Software Update**
displays and in whether installation requires a restart. **Install only one
method at a time**, and remove any old OTA or DNS profile first.

|  | ⭐ Method 1 — tvOS profile *(recommended)* | Method 2 — DNS profile |
| --- | --- | --- |
| **Software Update says** | **“iOS is up to date”** | **“Unable to check for updates”** |
| **How it works** | Apple-signed profile points the update catalog to tvOS | Apple update domains are blocked instantly with NextDNS |
| **Restart** | Yes, once during installation | **No restart** |
| **Extra app** | Adds Apple’s **Feedback** app (**Évaluation** in French) — normal, ignore it | None |
| **Signature** | ✅ Signed by Apple | ⚠️ Unsigned — iOS shows “Not Signed” |
| **Hosted here** | No — linked from betaprofiles.dev | Yes — [`OTA-Blocker.mobileconfig`](OTA-Blocker.mobileconfig) |
| **Expires** | 20 May 2027 | Never |
| **Best for** | Most users | Users who do not want to restart |

> [!TIP]
> **Short version:** pick the **tvOS profile** for the clean
> “iOS is up to date” result, or the **DNS profile** if you refuse to restart.

---

## ⭐ Method 1 — Apple-signed tvOS profile

This is the proven method used by the jailbreak community for years. The
profile changes the update catalog your iPhone queries from the iOS catalog to
the **tvOS catalog**. That catalog contains no compatible iPhone update, so
**Settings → General → Software Update** honestly reports:

> **iOS is up to date**

### Install

Open this link **in Safari on your iPhone** — iOS cannot install profiles
from WhatsApp, Discord, TikTok, or other in-app browsers:

### [⬇️ Install the tvOS 26 profile](https://betaprofiles.dev/dl/block-ota/noota-26.mobileconfig)

If the direct link does not work, use the install page instead:

### [betaprofiles.dev — Block OTA](https://betaprofiles.dev/install/block-ota/)

Then, on your iPhone:

1. Tap **Allow** when iOS asks to download the configuration profile.
2. Open **Settings → Profile Downloaded → Install** within 8 minutes
   (downloaded profiles disappear after that — just tap the link again).
3. Enter your passcode and confirm.
4. **Restart** when iOS asks. The restart is required because iOS reloads
   managed system preferences during startup.
5. Open **Settings → General → Software Update** and verify that it says
   **“iOS is up to date.”**

### Good to know

- 📱 **Feedback / Évaluation app:** installing this profile also adds
  Apple’s **Feedback** app to your home screen — it is called
  **Évaluation** in French. That is completely normal for this beta profile;
  you can simply ignore the app. It installs nothing else.
- It does **not** install another iOS version or any Apple TV software. It
  only changes which Apple update catalog the iPhone queries.
- The current profile **expires on 20 May 2027**. After that date, install
  the next available profile to keep blocking updates.
- This Apple-signed profile is marked **“Do not distribute.”** It is
  therefore **linked, not hosted or redistributed in this repository**.
  Nobody else can create or re-sign it.

---

## Method 2 — NextDNS instant-block profile

Our own unsigned DNS profile is hosted in this repository. It sends only
five Apple update domains to **NextDNS**, where they are blocked
immediately:

| Blocked domain | Purpose |
| --- | --- |
| `mesu.apple.com` | Software-update catalog |
| `gdmf.apple.com` | Update eligibility / device map |
| `swscan.apple.com` | Software-update scan |
| `appldnld.apple.com` | Update downloads |
| `xp.apple.com` | Update-related services |

All other DNS requests continue to use your normal resolver, so browsing,
apps, and everything else stay untouched.

### Install

Open the install page **in Safari on your iPhone** and tap
**Install the DNS profile**:

### [⬇️ Open the OTA Blocker install page](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)

Direct profile file:

```text
https://mr3242-scripter.github.io/OTA-Blocker-Profile/OTA-Blocker.mobileconfig
```

Then, on your iPhone:

1. Tap **Allow** when iOS asks to download the configuration profile.
2. Open **Settings → Profile Downloaded → Install** within 8 minutes.
3. Confirm the **“Not Signed”** warning. This is expected for a homemade
   profile — you can review the file in this repository before installing.
4. If iOS asks which DNS configuration to use, select **OTA Blocker DNS**
   under **Settings → General → VPN & Device Management → DNS**.
5. Open **Settings → General → Software Update**.

The expected result is:

> **Unable to check for updates**

That error means the update check was blocked instantly instead of spinning.
The DNS profile applies immediately and **does not require a restart**. If
the very first check still spins because of a cached answer, toggle
**Airplane Mode** once and try again.

### NextDNS configuration

The shipped profile uses NextDNS configuration `257b93`, published in this
repository at the owner’s request. Anyone installing it uses that
configuration’s denylist for the five Apple update domains above. No
password or account credential is included in the profile.

To use **your own** NextDNS configuration instead:

1. Create a free configuration at [nextdns.io](https://nextdns.io).
2. Add the five domains above to its **Denylist**.
3. Edit [`OTA-Blocker.mobileconfig`](OTA-Blocker.mobileconfig) and change
   `ServerURL` to:

   ```text
   https://dns.nextdns.io/<your-config-id>
   ```

4. Host the edited profile somewhere Safari can download it, then install
   it the same way.

---

## Before you install

Complete these checks first, so an already-downloaded update cannot slip
through:

- [ ] **Automatic Updates off** — Settings → General → Software Update →
  Automatic Updates. Turn off automatic download **and** automatic install.
- [ ] **Delete any pending update** — Settings → General → iPhone Storage.
  Select the iOS update and delete it.
- [ ] **Beta Updates off** — Settings → General → Software Update →
  Beta Updates → Off, if available.
- [ ] **Remove old profiles** — Settings → General → VPN & Device
  Management. Keep only one OTA-blocking method installed.
- [ ] **Use Safari** — copy the install-page address into Safari if you
  opened it inside another app.

---

## How it works

### Why the tvOS profile says “iOS is up to date”

“iOS is up to date” is the result of a **successful** update check: Apple’s
catalog answered and confirmed that no update applies to the device. The
Apple-signed tvOS profile rewrites the catalog address itself, so the iPhone
asks the **tvOS catalog**, finds no compatible iPhone update, and correctly
reports that iOS is up to date. The restart exists because managed system
preferences are reloaded at startup. As a side effect, Apple’s **Feedback**
app (**Évaluation** in French) appears — a normal part of this beta
profile.

### Why the DNS profile cannot say “iOS is up to date”

DNS can only change where a hostname points. It cannot change the
update-catalog URL or audience, and TLS requires a certificate for Apple’s
update hostnames that only Apple can present. A DNS profile can therefore
**stop** the check — instantly, thanks to the NextDNS denylist — but it can
never complete it successfully. That is why Software Update shows
“Unable to check for updates” instead.

### About the unsigned tvOS copy in this repository

This repository also contains
[`OTA-Blocker-tvOS.mobileconfig`](OTA-Blocker-tvOS.mobileconfig), an
unsigned structural copy kept **only as documentation** of how the real
profile is built.

> [!WARNING]
> **Do not install the unsigned copy.** iOS will report it as an invalid
> profile. The payload used by the real tvOS profile is accepted only when
> the profile is signed by Apple; editing the copy or signing it with a
> non-Apple certificate cannot make it installable.

The installable options are only:

1. The Apple-signed tvOS profile linked in [Method 1](#-method-1--apple-signed-tvos-profile).
2. The NextDNS profile hosted in this repository, [Method 2](#method-2--nextdns-instant-block-profile).

---

## Frequently asked questions

<details>
<summary><b>The buttons do nothing when I tap them.</b></summary>

You are almost certainly inside an in-app browser (WhatsApp, Discord,
TikTok…). iOS only installs configuration profiles from **Safari**. Copy
the install-page address, paste it into Safari, and tap the button there:

```text
https://mr3242-scripter.github.io/OTA-Blocker-Profile/
```

</details>

<details>
<summary><b>iOS says “Invalid profile”. What happened?</b></summary>

That is the unsigned documentation copy
(`OTA-Blocker-tvOS.mobileconfig`). It can never install, because iOS only
accepts that payload from a profile signed by Apple. Delete the downloaded
profile in **Settings → General → VPN & Device Management**, then use one
of the two installable methods above.

</details>

<details>
<summary><b>What is this “Feedback” / “Évaluation” app that appeared?</b></summary>

It comes with the Apple-signed tvOS profile. **Feedback** is its English
name; **Évaluation** is its French name. It is a normal part of the beta
profile and installs nothing else — you can simply ignore it. Removing the
tvOS profile removes it too.

</details>

<details>
<summary><b>Does the tvOS profile install Apple TV software on my iPhone?</b></summary>

No. It only changes which update catalog your iPhone queries — the tvOS
catalog instead of the iOS catalog. No other iOS version and no Apple TV
software is installed.

</details>

<details>
<summary><b>I still see an update / a red badge. Why?</b></summary>

Work through the [Before you install](#before-you-install) checklist: an
update that was already downloaded stays offered until you delete it in
**Settings → General → iPhone Storage**, and Automatic Updates must be
off. Also make sure only **one** blocking profile is installed, and — for
the DNS method — that **OTA Blocker DNS** is the selected DNS
configuration. Toggling Airplane Mode once clears a cached DNS answer.

</details>

<details>
<summary><b>Is staying on an old iOS safe?</b></summary>

It is a deliberate trade-off: you miss Apple security fixes while you
stay. People do it to preserve a jailbreakable version — for example
iOS 27.0–27.2.1. If that is your goal, **do not update to iOS 27.3**.

</details>

---

## Remove the profile

1. Open **Settings → General → VPN & Device Management**.
2. Select the profile.
3. Tap **Remove Profile** and enter your passcode.
4. **Restart** after removing the tvOS profile. The DNS profile stops
   immediately, without a restart.

After removal, updates work normally again — and your iPhone may
immediately offer the latest iOS version. Remove the profile only when you
are ready.

---

## Safety notes

- Staying on an older iOS version means missing Apple security fixes. Do
  this only as a deliberate trade-off, such as preserving a jailbreakable
  version.
- If you are targeting the iOS 27.0–27.2.1 range, **do not update to
  iOS 27.3**.
- Never install configuration profiles from sources you do not trust.
  Review this repository’s DNS profile before installing it.
- The Apple-signed tvOS profile belongs to Apple and is only linked here,
  never hosted or redistributed.
- This project is not affiliated with Apple Inc. or NextDNS.

---

<div align="center">

### [⬇️ Open the install page in Safari](https://mr3242-scripter.github.io/OTA-Blocker-Profile/)

**Stay on your iOS. Block the update.**

<sub>OTA Blocker Profile · Updated 20 December 2026</sub>

</div>
