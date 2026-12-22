# MDM Reporting Tool

A native macOS (SwiftUI) app that connects to your MDM platform's API and generates polished, branded, exportable audit reports — for **Jamf Pro**, **Jamf School**, **Microsoft Intune**, **Iru** and **Fleet** — from a single guided workflow.

Rather than clicking through each MDM console to piece together a configuration snapshot, you pick a platform, authenticate, choose your sections, and the tool pulls everything over the API and renders it into a self-contained interactive HTML report — optionally with a PDF or DOCX alongside.

<img src="images/01-mdm-selection.png" alt="Choose your MDM" width="760">

*Workspace ONE is shown as **Coming soon** and can't be selected yet.*

---

## Highlights

| | |
|---|---|
| **Five MDM platforms** | Jamf Pro (75 sections), Jamf School (14), Microsoft Intune via Graph (45, covering macOS, iOS, Windows, Android and Linux), Iru (17) and Fleet (26) |
| **Branded HTML reports** | Interactive, filterable, collapsible, light/dark, printable — one self-contained file |
| **Export formats** | HTML, HTML + PDF, HTML + DOCX |
| **Guidance document** | *Coming soon.* A companion `.docx` with Findings / Impact / Details / Recommendations per section |
| **Security compliance** | Fleet-wide FileVault, Gatekeeper, SIP, firewall and other security settings, plus XProtect definitions compared with Apple's latest releases, and login banner / password hint checks |
| **Security audit** | Jamf Compliance Benchmarks checked against the mSCP baselines the instance actually uses |
| **App version check** | Installed app versions across the fleet compared with the latest on Homebrew, optionally limited to Macs with recent inventory |
| **Scheduled agents** | Run reports unattended and deliver by email, webhook, or HTTP upload |
| **Report diffing** | Compare two saved HTML reports and see exactly what changed |
| **Credential safety** | Everything sensitive lives in the macOS Keychain, including agent webhook URLs and upload auth headers, with saved server profiles for every platform |
| **Secrets kept out of reports** | Passwords, shared secrets, SCEP challenges and certificate identities in profiles, and likely credentials in scripts, are shown as `[REDACTED]` |
| **Honest about gaps** | If something couldn't be fetched, the report, the completion screen and any webhook say so. A partial result is never shown as an all-clear |
| **Read-only and local** | Never writes to your MDM; no vendor backend, no telemetry. See the [[Security FAQ]] |
| **Permission check** | Checks what the credentials can read before a run starts, on every platform |
| **Demo reports** | A sample *ACME Corporation* report for any platform, with no sign-in |
| **Identifies itself to Jamf** | Every Jamf request carries the User-Agent `MDM-Reporting-Tool/<version>`. See [[Jamf Integration Reference]] |

---

## What's new in 1.1.0

- **Two new platforms: [Jamf School](Connecting-to-Jamf-School) and [Fleet](Connecting-to-Fleet).** Jamf School has 14 sections covering locations, devices, users, classes, apps and profiles. Fleet has 26, covering hosts, policies, reports, labels, MDM, software and vulnerabilities, with a platform filter.
- **Jamf Pro signs in through the Jamf Platform API.** The sign-in screen asks for a Jamf Account integration's client ID and secret, region, and Environment or Tenant ID. A Pro / Classic sign-in is only asked for if you select API Integrations, API Roles or LAPS Settings. Signing in with an Environment ID also covers Platform Blueprints. See [[Connecting to Jamf Pro]].

  ![Jamf Pro authentication](images/02-jamf-auth.png)
- **Three new Jamf Pro sections:** SSO Flow Protocols, Directory Cache Sync Status and Mass Action Logs.
- **Intune covers Windows, Android and Linux.** A new **Select Intune Platforms** step picks the platforms, with 14 new platform sections and 9 new tenant and app sections (45 in all). **Unassigned Resources** covers every platform you select.
- **Two new Iru sections:** Licensing and Audit Log (Recent Events).
- **Permission checks for every platform.** Intune, Iru, Fleet and Jamf School now check what the credentials can read after signing in, as Jamf Pro does.
- **Demo reports for every platform.** **Try a Demo Report** on the MDM screen is always available, during the trial too, and has a menu to pick the platform.

  <img src="images/27-demo-report-menu.png" alt="Try a Demo Report menu" width="560">
- **Scheduled agents** can report on Jamf School and Fleet, use a Jamf Platform API sign-in, and remember the Intune and Fleet platforms to cover. See [[Automated Reports]].
- **A new look:** a new app logo and brand colours, in light and dark mode.

  <img src="images/26-mdm-selection-dark.png" alt="Choose your MDM in dark mode" width="560">
- **Workspace ONE** is shown on the MDM screen as **Coming soon**. It can't be selected yet.

## What's new in 1.0.4 and 1.0.5

- **7-day free trial.** The trial is now 7 days instead of 72 hours, with everything unlocked.
- **Demo mode after the trial.** When the trial ends without a licence, the app no longer runs Settings-only reports. It shows the sample **ACME Corporation** demo report instead, and Jamf Pro, Intune and Iru need a licence. See [[Licensing]].
- **Jamf Platform API.** Add optional Jamf Platform API credentials on the Jamf Pro sign-in screen to include the new **Platform Blueprints** section. Saved Servers has a **Jamf Platform API** tab. *Changed in 1.1.0:* these credentials are now asked for when you tick Platform Blueprints, or taken from the main sign-in. See [Connecting to Jamf Pro](Connecting-to-Jamf-Pro#platform-blueprints).
- **Seven new Jamf Pro sections:** Webhooks, User Extension Attributes and Disk Encryption Configurations (Settings), Patch Management and Restricted Software (Computers), Platform Blueprints (Jamf Platform) and macOS Update Currency (Security). See [[Report Sections]].
- **Jamf requests identify the app.** Every request to Jamf Pro and the Jamf Platform API carries the User-Agent `MDM-Reporting-Tool/<version>`. See [[Jamf Integration Reference]].

## What's new in 1.0.2

- **Secret redaction** in profile XML, `.mobileconfig` downloads and script bodies across all three platforms. See [[Report Sections]].
- **Incomplete-data warnings** at the top of the report, on the completion screen and in webhook summaries. See [[The HTML Report]].
- **Microsoft Teams Workflows** webhooks (Power Automate) are supported, as well as the older connector URLs.
- **Automated reports** keep webhook URLs and upload auth headers in the Keychain, check email and upload settings before saving, and fail the run if delivery fails. See [[Automated Reports]].
- **Safer saved credentials**: deleting a saved server or clicking **Clear Saved** asks first and names any automated reports that use it. Unticking **Save to Keychain** no longer deletes credentials that are already saved.
- **Save folders** chosen in Preferences or for an agent keep working after the app restarts. With no save folder set, reports from all three platforms now go straight to the Desktop, named `JamfReport-<timestamp>`, `IntuneReport-<timestamp>` or `IruReport-<timestamp>`.
- **Licensing**: a 72-hour offline grace period, clearer status messages, and a confirmed **Deactivate** that no longer removes the licence silently when offline. See [[Licensing]].
- **Application Version Check** handles auto-updating apps that Homebrew doesn't version, compares versions numerically, and warns when the fleet scan was incomplete.
- **Quitting** while a report or automated report is running now asks first. Closing the window leaves the app, and its scheduled agents, running.
- Throttled API requests (HTTP 429, 503, 504) are retried automatically.

## Where to start

| Page | What's on it |
|---|---|
| **[[Getting Started]]** | Requirements, installing the app, and a full walkthrough of the workflow |
| **[[Connecting to Jamf Pro]]** | Platform API sign-in, the extra Pro / Classic sign-in, saved servers, permissions |
| **[[Connecting to Jamf School]]** | Network ID, API key, saved servers |
| **[[Connecting to Microsoft Intune]]** | Entra app registration, Graph scopes, saved tenants |
| **[[Connecting to Iru]]** | Tenant subdomain, API token, saved tenants |
| **[[Connecting to Fleet]]** | Server URL, API token, platforms |
| **[[Report Sections]]** | Everything each platform can report on |
| **[[The HTML Report]]** | What the generated report looks like and what it can do |
| **[[Security Audit]]** | The Jamf Compliance Benchmarks / mSCP audit pass |
| **[[Application Version Check]]** | Installed versions compared with Homebrew |
| **[[Automated Reports]]** | Scheduled agents and delivery options |
| **[[Comparing Reports]]** | Diffing two reports |
| **[[Preferences]]** | Appearance, branding, save paths |
| **[[Troubleshooting]]** | Diagnostics, debug mode, common failures |
| **[[Licensing]]** | The 7-day free trial, the demo reports, and activating a licence |
| **[[Jamf Integration Reference]]** | The Jamf endpoints the app reads, the privileges for each section, its User-Agent, and how it limits load on Jamf Pro |
| **[[Support]]** | How to get help and contact MDM Magic |
| **[[Security FAQ]]** | Answers for security teams approving the tool: TLS, storage, access, tokens |
