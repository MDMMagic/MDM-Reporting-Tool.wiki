# Getting Started

## Requirements

- **macOS 15.0 or later**
- A **licence key**, once the 72-hour free trial ends, for anything beyond Jamf Pro settings reports. Without one, the app runs in a limited mode; see [[Licensing]].
- API credentials for whichever platform you're reporting on:

| Platform | Needs |
|---|---|
| Jamf Pro | Server URL plus either a username/password or an API client — see [[Connecting to Jamf Pro]] |
| Microsoft Intune | An Entra app registration — see [[Connecting to Microsoft Intune]] |
| Iru | Tenant subdomain and API token — see [[Connecting to Iru]] |

## Installing

The app ships as an installer package — there's nothing to build.

1. Download the latest `.pkg` from **[Releases](https://github.com/MDMMagic/MDM-Reporting-Tool/releases/latest)**.
2. Double-click it and follow the installer.
3. Launch **MDM Reporting Tool** from `/Applications`.
4. The 72-hour free trial starts on first launch, with everything unlocked. Activate your licence any time — see [[Licensing]].

The package is signed with a Developer ID certificate and notarised by Apple, so it installs without any Gatekeeper warnings.

### Deploying with MDM

It's an ordinary signed installer package, so it can be uploaded to Jamf Pro, Intune or anything else and deployed like any other package — or installed on the command line:

```bash
sudo installer -pkg /path/to/MDMReportingTool.pkg -target /
```

Each machine still activates its own licence — see [[Licensing]].

### Updating

Download the newer package and run it over the top. The app is replaced in place; preferences, saved server profiles, scheduled agents and anything held in the Keychain are left alone.

### Uninstalling

Deactivate the licence first (**About → Manage License → Deactivate Licence**) so the key is released from the machine, then delete the app from `/Applications`. Preferences and the debug log stay in `~/Library/Application Support/com.mdmmagic.MDMReportingTool/`, and saved credentials stay in the Keychain until you remove them.

---

## The workflow

The progress bar across the top shows six stages: **MDM → Authenticate → Options → Sections → Generate → Done**. You can go back at any point.

Jamf Pro runs have two more optional screens inside the Sections stage:

| Platform | Screens |
|---|---|
| **Jamf Pro** | MDM → Authenticate → Options → Sections → Check Application Versions → Report Extras → Generate → Done |
| **Microsoft Intune** / **Iru** | MDM → Authenticate → Options → Sections → Generate → Done |

### 1 · MDM

Pick the platform to report on. Once the trial has ended, only Jamf Pro can be selected without a licence.

![Choose your MDM](images/01-mdm-selection.png)

### 2 · Authenticate

Enter credentials for the selected platform. Nothing continues until the connection has actually been tested, so a bad URL or an expired secret surfaces here rather than halfway through a run. Credentials can be saved to the macOS Keychain, and every platform supports saved server profiles for quick reconnects.

![Jamf Pro authentication](images/02-jamf-auth.png)

For Jamf, the tool also preflights the account's privileges before continuing — see [[Connecting to Jamf Pro]].

![Permissions verified](images/05-permissions-verified.png)

### 3 · Options

Choose the output format, optionally turn on raw-API debug capture, and add a Microsoft Teams and/or Slack webhook to be notified when the report is ready. PDF/DOCX output and webhooks need a licence once the trial has ended.

![Output and integrations](images/06-output-integrations.png)

| Output format | Produces |
|---|---|
| **HTML Only** | The interactive report (default) |
| **HTML + PDF** | Report plus a paginated PDF export |
| **HTML + DOCX** | Report plus an Office Open XML document |

This step is optional — **Skip** takes the defaults.

### 4 · Sections

Every section is opt-in, grouped by area, with select-all and per-group clear controls. The **Customise Report** panel lets you override the report title and footer for this run only, and add a customer logo to the report's top banner.

![Select report sections](images/07-jamf-sections.png)

See [[Report Sections]] for the full list per platform.

For Jamf, each part of the **Unused** group (Settings, Computers, Mobile Devices) can only be selected when at least one section from the matching main group is selected.

Once the trial has ended, only the Jamf **Settings** sections can be selected without a licence. The others show **Licensed Only**.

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

A run can be cancelled at any point.

### 6 · Done

The completion screen shows how many sections ran and how many API calls they took. It has buttons to open the report, PDF and DOCX, to show the folder in Finder, and to open the debug folder if debug mode was on.

![Report complete](images/10-report-complete-jamf.png)

The same screen for Intune and Iru runs — the counts reflect how many sections you selected:

<p align="center">
  <img src="images/13-report-complete-intune.png" alt="Intune report complete" width="49%">
  <img src="images/15-report-complete-iru.png" alt="Iru report complete" width="49%">
</p>

---

## Where reports are saved

| Run | Folder |
|---|---|
| **Jamf Pro** | The save path set in [[Preferences]] if it exists and is writable, else `~/Desktop/JamfReport`, else `~/Documents/JamfReport` |
| **Microsoft Intune** | `~/Desktop/IntuneReport`, falling back to `~/Documents/IntuneReport` |
| **Iru** | `~/Desktop/IruReport`, falling back to `~/Documents/IruReport` |
| **Agents** | The agent's own save folder if set, else `~/Desktop/AgentReports/<Agent Name>` — see [[Automated Reports]] |

Filenames are timestamped, e.g. `iru_report_20260922_183456.html`, so runs never overwrite each other. That's what makes [[Comparing Reports]] useful. If debug mode is on, the raw API responses go in a `debug-<timestamp>` folder in the app's Application Support folder, not next to the report. See [[Troubleshooting]].
