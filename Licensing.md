# Licensing

> [!WARNING]
> **Licence purchasing is not available at the moment, but will be in the near future.** If you would like a licence, email [licensing@mdmmagic.au](mailto:licensing@mdmmagic.au) to be notified once purchasing becomes available. In the meantime, every new install includes a 72-hour free trial with all features unlocked.

Every new install starts with a **72-hour free trial** with every feature unlocked. When the trial ends, the app keeps working in a limited mode that covers Jamf Pro settings reports only. A licence unlocks everything else again.

<p align="center">
  <img src="images/24-license.png" alt="Licence" width="450">
  <img src="images/25-about.png" alt="About" width="420">
</p>

## Licence status

The badge in the app header shows where you stand:

| Badge | Meaning |
|---|---|
| **TRIAL · 71h 12m** | Free trial, with the time remaining. Everything is unlocked |
| **EXPIRED** | The trial has ended and no licence is active. Limited mode |
| **Licensed** | A licence is active on this Mac. Everything is unlocked |

During the trial, the MDM selection screen shows *"Free trial — … remaining. Enter a License Key to keep full access."* After it ends, it shows **Trial expired — Enter License Key to unlock all platforms**. Clicking the header badge opens the licence window.

## What works after the trial

| Feature | Trial expired, no licence | Trial or licensed |
|---|---|---|
| Jamf Pro HTML reports | ✅ | ✅ |
| Jamf Pro **Settings** sections (API integrations, roles, SMTP, SSO, LAPS and more) | ✅ | ✅ |
| Jamf **Computers**, **Mobile Devices**, **Security**, **Analysis** and **Unused** sections | — | ✅ |
| **Microsoft Intune** and **Iru** | — | ✅ |
| Jamf **API Client** authentication (username/password always works) | — | ✅ |
| **[[Security Audit]]** | — | ✅ |
| **[[Application Version Check]]** | — | ✅ |
| **PDF / DOCX** export | — | ✅ |
| **Teams / Slack** webhooks | — | ✅ |
| **Save to Keychain** | — | ✅ |
| **Automated reports** (agents) | — | ✅ |

Locked options are greyed out and show a padlock with **Licensed Only**. Clicking it opens the licence window. If the trial ends while one of these options is switched on, it's switched off for you.

## Activating a licence

1. Click the header badge, or **Manage License** in the About window.
2. Enter your key. Keys look like `MDMRT-XXXXXXXX-XXXXXXXX-XXXXXXXX`.
3. Click **Activate**.

Once it's active, the licence window shows the key with the middle two groups hidden (`MDMRT-••••••••-••••••••-XXXXXXXX`), so it's safe to have on screen.

Each licence is activated on one Mac. If you deploy the app with MDM, every machine still needs activating.

Activation links the key to a random ID the app creates for this Mac and keeps in the Keychain. No serial number or other hardware ID is sent. If macOS is reinstalled, or that Keychain item is deleted, the Mac counts as a new machine: deactivate first, or contact MDM Magic through [mdmmagic.au](https://mdmmagic.au) to have the key released.

## Moving a licence to another Mac

On the old Mac, **make sure you're online**, then open the licence window and click **Deactivate Licence**. The key is released and can be activated on another Mac. If you're offline, the licence is only removed from that Mac and the key stays linked to it: contact MDM Magic through [mdmmagic.au](https://mdmmagic.au) to have it released.

Licences can be bought at [mdmmagic.au](https://mdmmagic.au).
