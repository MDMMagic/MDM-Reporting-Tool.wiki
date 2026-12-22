# Getting Started

## Requirements

- **macOS 26 Tahoe or later**
- For Jamf Pro: **Jamf Pro 11 or later**, Jamf Cloud or on-premises. Where a newer API endpoint isn't available, the app falls back to an older one
- A **licence key** once the 7-day free trial ends. Without one, only the sample demo report is available; see [[Licensing]].
- API credentials for whichever platform you're reporting on:

| Platform | Needs |
|---|---|
| Jamf Pro | Server URL plus a Jamf Account API integration (client ID and secret, region, Environment or Tenant ID). A Jamf Pro username/password or API client too, only for API Integrations, API Roles and LAPS Settings — see [[Connecting to Jamf Pro]] |
| Jamf School | Server URL, Network ID and API key — see [[Connecting to Jamf School]] |
| Microsoft Intune | An Entra app registration — see [[Connecting to Microsoft Intune]] |
| Iru | Tenant subdomain and API token — see [[Connecting to Iru]] |
| Fleet | Server URL and an API token — see [[Connecting to Fleet]] |

## Installing

The app ships as an installer package — there's nothing to build.

1. Download the latest `.pkg` from **[Releases](https://github.com/MDMMagic/MDM-Reporting-Tool/releases/latest)**.
2. Double-click it and follow the installer.
3. Launch **MDM Reporting Tool** from `/Applications`.
4. The 7-day free trial starts on first launch, with everything unlocked. Activate your licence any time — see [[Licensing]].

The package is signed with a Developer ID certificate and notarised by Apple, so it installs without any Gatekeeper warnings.

### Deploying with MDM

It's an ordinary signed installer package, so it can be uploaded to Jamf Pro, Intune or anything else and deployed like any other package — or installed on the command line:

```bash
sudo installer -pkg /path/to/MDMReportingTool.pkg -target /
```

Each machine still activates its own licence — see [[Licensing]].

### Updating

Download the newer package and run it over the top. The app is replaced in place; preferences, saved server profiles, scheduled agents and anything held in the Keychain are left alone.

### Closing and quitting

The app has a single window. Closing it (⌘W) leaves the app running so scheduled agents keep working. Click the Dock icon to bring the window back.

Quitting (⌘Q, or the power button in the header) asks you to confirm if a report is being generated or an automated report is running. It doesn't ask when the Mac is logging out, restarting or shutting down.

### Uninstalling

Deactivate the licence first (**About → Manage License → Deactivate Licence**) so the key is released from the machine, then delete the app from `/Applications`. Preferences and the debug log stay in `~/Library/Application Support/com.mdmmagic.MDMReportingTool/`, and saved credentials stay in the Keychain until you remove them.

---

## The workflow

The progress bar across the top shows six stages: **MDM → Authenticate → Options → Sections → Generate → Done**. You can go back at any point.

Some platforms have extra screens inside the Sections stage:

| Platform | Screens |
|---|---|
| **Jamf Pro** | MDM → Authenticate → Options → Sections → Check Application Versions → Report Extras → Generate → Done |
| **Microsoft Intune** / **Fleet** | MDM → Authenticate → Options → Select Platforms → Sections → Generate → Done |
| **Jamf School** / **Iru** | MDM → Authenticate → Options → Sections → Generate → Done |

### 1 · MDM

Pick the platform to report on: **Jamf Pro**, **Jamf School**, **Microsoft Intune**, **Iru** or **Fleet**. **Workspace ONE** is shown as **Coming soon** and can't be selected yet. Once the trial has ended, every platform shows **Requires License** and opens the licence window.

<p align="center">
  <img src="images/01-mdm-selection.png" alt="Choose your MDM (light mode)" width="49%">
  <img src="images/26-mdm-selection-dark.png" alt="Choose your MDM (dark mode)" width="49%">
</p>

#### Try a Demo Report

**Try a Demo Report**, under the platforms, makes a sample report for the fictitious *ACME Corporation* with no sign-in and no network. Pick the platform from its menu. The report has a banner at the top saying it's sample data, and is saved as `DemoReport-<Platform>-<timestamp>.html`, for example `DemoReport-JamfPro-…` or `DemoReport-Fleet-…`.

*Changed in 1.1.0:* the demo report used to be Jamf Pro only and only offered once the trial had ended. It's now always available, for every platform.

<img src="images/27-demo-report-menu.png" alt="Try a Demo Report menu" width="560">

### 2 · Authenticate

Enter credentials for the selected platform. Nothing continues until the connection has actually been tested, so a bad URL or an expired secret surfaces here rather than halfway through a run. Credentials can be saved to the macOS Keychain, and every platform supports saved server profiles for quick reconnects.

Spaces and line breaks pasted around IDs, tokens and URLs are trimmed for you.

**Save to Keychain** only affects this connection. Leaving it unticked no longer deletes credentials you saved before, because automated reports may depend on them. To remove saved credentials, use **Clear Saved**. It asks you to confirm and names any automated reports that will stop working.

![Jamf Pro authentication](images/02-jamf-auth.png)

After signing in, every platform checks what the credentials can read and shows what's granted and what's missing. A missing permission doesn't stop you: **Proceed Anyway** continues, and sections that need it show no data. *New in 1.1.0* for Jamf School, Intune, Iru and Fleet. For Jamf Pro, see [[Connecting to Jamf Pro]].

![Permissions verified](images/05-permissions-verified.png)

### 3 · Options

Choose the output format, optionally turn on raw-API debug capture, and add a Microsoft Teams and/or Slack webhook to be notified when the report is ready. These need a licence once the trial has ended.

![Output and integrations](images/06-output-integrations.png)

| Output format | Produces |
|---|---|
| **HTML Only** | The interactive report (default) |
| **HTML + PDF** | Report plus a paginated PDF export |
| **HTML + DOCX** | Report plus an Office Open XML document |

This step is optional — **Skip** takes the defaults.

#### Intune and Fleet only: Select Platforms

Choose the device platforms the report covers. **Select All** and **Select None** are at the top.

| Platform | Choices | Effect |
|---|---|---|
| **Microsoft Intune** | macOS, iOS / iPadOS, Windows, Android, Linux | Only the sections for the chosen platforms are shown. Tenant, Apps and Analysis sections are always available |
| **Fleet** | macOS, Windows, Linux, iOS / iPadOS, Android, ChromeOS | Hosts, OS versions, policies, labels, reports and profiles are filtered to the chosen platforms. Instance-wide sections aren't affected |

### 4 · Sections

Every section is opt-in, grouped by area, with select-all and per-group clear controls. The **Customise Report** panel lets you override the report title and footer for this run only, and add a customer logo to the report's top banner.

![Select report sections](images/07-jamf-sections.png)

See [[Report Sections]] for the full list per platform.

For Jamf, each part of the **Unused** group (Settings, Computers, Mobile Devices) can only be selected when at least one section from the matching main group is selected.

#### Jamf only: Check Application Versions

An optional step that compares the app versions installed across your managed Macs with the latest on Homebrew, optionally only for Macs with a recent inventory update. You can run the check here and see the results straight away, or leave it to run with the report. See [[Application Version Check]].

#### Jamf only: Report Extras

Optional add-ons:

![Report extras](images/08-report-extras.png)

- **Guidance Document**: *coming soon*. Shown on this screen but can't be turned on yet
- **Security Audit**: see [[Security Audit]]

Neither the version check nor the extras depends on the section checkboxes. You can select no sections and generate a report containing only the version check or the Security Audit.

### 5 · Generate

Each selected section runs against the live API, with overall progress, the current operation, and a running list of completed work.

![Generating report](images/09-generating.png)

A run can be cancelled at any point. Cancelling stops the run straight away, deletes any report files it had already written, and sends no webhook notifications, so a half-finished report is never left behind.

If you try to quit the app while a report is generating, it asks you to confirm first.

### 6 · Done

The completion screen shows how many sections ran and how many API calls they took. It has buttons to open the report, PDF and DOCX, to show the folder in Finder, and to open the debug folder if debug mode was on.

If anything couldn't be fetched, or a webhook failed, an orange **Some data may be incomplete** box lists the problems (the first six, with the rest in the report). Treat those parts of the report as unverified.

![Report complete](images/10-report-complete-jamf.png)

The same screen for other platforms' runs — the counts reflect how many sections you selected:

<p align="center">
  <img src="images/13-report-complete-intune.png" alt="Intune report complete" width="49%">
  <img src="images/15-report-complete-iru.png" alt="Iru report complete" width="49%">
</p>

---

## Where reports are saved

| Run | Folder |
|---|---|
| **All platforms** | The save folder set in [[Preferences]] if it exists and is writable, else the Desktop (`~/Desktop`), else `~/Documents/JamfReport` |
| **Agents** | The agent's own save folder if set, else `~/Desktop/AgentReports/<Agent Name>` — see [[Automated Reports]] |

> **Changed in 1.0.2:** Reports used to go to a `JamfReport`, `IntuneReport` or `IruReport` folder on the Desktop. With no save folder set, all three platforms now save straight to the Desktop. Reports already in the old folders aren't moved.

A save folder chosen in Preferences keeps working after the app restarts. If you chose it in an earlier version and reports start landing in the default folder, choose it again in [[Preferences]].

Filenames start with the platform and are timestamped, e.g. `JamfReport-20261022_183456.html`, `JamfSchoolReport-…`, `IntuneReport-…`, `IruReport-…` or `FleetReport-…`, so runs never overwrite each other. A PDF or DOCX export has the same name as its report. Reports made before 1.0.2 were named like `iru_report_20260922_183456.html`. That's what makes [[Comparing Reports]] useful. If debug mode is on, the raw API responses go in a `debug-<timestamp>` folder in the app's Application Support folder, not next to the report. See [[Troubleshooting]].
