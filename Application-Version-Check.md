# Application Version Check

An optional Jamf-only step that shows which versions of an app are **actually installed** across your managed Macs, and compares them with the latest version on Homebrew.

It appears as its own wizard step, **Check Application Versions**, after you pick report sections and before **Report Extras**. It's switched off by default and doesn't depend on which report sections you picked. If you only want the version check, select no sections and turn this on.

---

## How to use it

1. Turn on **Run an application version check**.
2. Type one or more app names, e.g. `Google Chrome`, `Zoom`, `Microsoft Word`. Use **Add Application** to add more rows.
3. Click **Check Versions** to run the check straight away and see the results in the app. You can also just click **Continue**, and the check will run while the report generates.

When you check in the app, the report reuses those results instead of scanning the fleet again.

## What it checks

| Check | Source |
|---|---|
| **Installed versions** | Each managed Mac's own application inventory in Jamf Pro (`computers-inventory`, `APPLICATIONS` section), counted by version. This is what's actually on disk, not what a policy or Patch Management title says should be there. |
| **Latest version** | Homebrew's public API ([formulae.brew.sh](https://formulae.brew.sh)), checking casks first and then formulae. Only the app name is sent. No device or user data is included. |
| **Update enforcement** | Your macOS configuration profiles, checked for the settings that apps with their own updater use to force updates (see below). |

## Status

| Status | Meaning |
|---|---|
| **Up to Date** | Every Mac with the app has the latest Homebrew version |
| **Mixed** | Some Macs have the latest version and some don't |
| **Outdated** | No Mac has the latest version |
| **Not Deployed** | The app wasn't found on any managed Mac |
| **Unknown** | No Homebrew match, so there's no latest version to compare against |

## Update enforcement detection

Some apps have their own updater, and you can force updates with a configuration profile. For these apps, the check looks through the settings domains in your macOS configuration profiles:

| App (matched by name) | Mechanism | Settings domain(s) |
|---|---|---|
| Google Chrome | Google Software Update (Keystone) | `com.google.keystone` |
| Word, Excel, PowerPoint, Outlook, OneNote, OneDrive, Teams, Microsoft 365 / Office | Microsoft AutoUpdate (MAU) | `com.microsoft.autoupdate2` |
| Microsoft Edge | Chromium update policies | `com.microsoft.edge` |
| Firefox | Firefox Enterprise Update Policy | `org.mozilla.firefox` |
| Brave | Chromium update policies | `com.brave.browser` |
| Zoom | Zoom Auto-Update Policy | `us.zoom.config` |
| Slack | Slack Auto-Update Policy | `com.tinyspeck.slackmacgap` |
| Citrix Workspace | Citrix Workspace Auto-Update Policy | `com.citrix.receiver.nomas` |
| VLC | Sparkle update settings | `org.videolan.vlc` |
| WhatsApp | Sparkle update settings | `net.whatsapp.whatsapp` |
| Adobe / Creative Cloud / Photoshop / Illustrator / Acrobat | Adobe Creative Cloud Update Policy | `com.adobe.acc` |

Each domain is checked against [ProfileManifests](https://github.com/DigiDNA/ProfileManifests), the manifest set that Jamf's **Application & Custom Settings** payload editor uses, to make sure it controls the app's updates. For example, Chrome's general `com.google.chrome` domain isn't used, because it covers every Chrome setting (homepage, extensions, SSO and so on), not just updates.

Each matching profile gets one of three results:

| Result | Meaning |
|---|---|
| **Confirmed** | The profile's payload configures one of the domains above, and the profile's name mentions "update". |
| **Name Match Only — Verify** | The profile is an **Application & Custom Settings** profile that configures a settings domain for the app, and its name mentions both the app and "update", but it doesn't use one of the domains above. Check the profile yourself. |
| **Requires Review** | The profile matched, but its name doesn't mention "update", so it may configure something else for the app (an SSO extension, for example). Check the profile yourself. |

Profiles that only mention the app in their name, such as a Login Items profile called "Login Item - Zoom", aren't counted.

If a tracked app has no matching profile, the result is **Not Detected**. Apps that aren't in the table show **Not tracked**, because the check can't tell whether their updates are enforced.

Enforcement detection needs **Read macOS Configuration Profiles**. If the account doesn't have it, the version check still runs without enforcement results.

## In the report

The results appear as an **Application Version Check** section, with one row per app: installed versions and device counts, latest Homebrew version, status, and update enforcement.

## Limitations

- **Jamf Pro only.**
- App names are matched loosely. A short or generic name can match more apps than you meant.
- Homebrew doesn't cover every app, and its version strings don't always match the version the app reports on the Mac.
- Scheduled reports don't run the version check. See [[Automated Reports]].
