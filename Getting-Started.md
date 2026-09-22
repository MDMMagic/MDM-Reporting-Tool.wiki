# Getting Started

## Requirements

- **macOS 15.0 or later**
- **Xcode** (Swift 5) to build from source
- A **licence key** — see [[Licensing]]
- API credentials for whichever platform you're reporting on:

| Platform | Needs |
|---|---|
| Jamf Pro | Server URL plus either a username/password or an API client — see [[Connecting to Jamf Pro]] |
| Microsoft Intune | An Entra app registration — see [[Connecting to Microsoft Intune]] |
| Iru | Tenant subdomain and API token — see [[Connecting to Iru]] |

## Building

```bash
git clone https://github.com/MDMMagic/MDMReportingTool-Internal.git
cd MDMReportingTool-Internal
open MDM_Reporting_Tool.xcodeproj
```

Run the `MDM_Reporting_Tool` scheme. Bundle identifier: `au.mdmmagic.MDMReportingTool`.

---

## The workflow

The whole app is one coordinator (`GlobalAppCoordinator` / `AppStep`) driving six steps. The progress bar across the top tracks where you are, and you can go back at any point.

### 1 · MDM

Pick the platform to report on.

![Choose your MDM](images/01-mdm-selection.png)

### 2 · Authenticate

Enter credentials for the selected platform. Nothing continues until the connection has actually been tested, so a bad URL or an expired secret surfaces here rather than halfway through a run. Credentials can be saved to the macOS Keychain.

![Jamf Pro authentication](images/02-jamf-auth.png)

For Jamf, the tool also preflights the account's privileges before continuing — see [[Connecting to Jamf Pro]].

![Permissions verified](images/05-permissions-verified.png)

### 3 · Options

Choose the output format, optionally enable raw-API debug capture, and point the run at a Microsoft Teams and/or Slack webhook to be notified when the report is ready.

![Output and integrations](images/06-output-integrations.png)

| Output format | Produces |
|---|---|
| **HTML Only** | The interactive report (default) |
| **HTML + PDF** | Report plus a paginated PDF export |
| **HTML + DOCX** | Report plus an Office Open XML document |

This step is optional — **Skip** takes the defaults.

### 4 · Sections

Every section is opt-in, grouped by area, with select-all and per-group clear controls. The **Customise Report** panel lets you override the report title and footer for this run only.

![Select report sections](images/07-jamf-sections.png)

See [[Report Sections]] for the full list per platform.

For Jamf, a **Report Extras** step follows, offering two independent optional passes:

![Report extras](images/08-report-extras.png)

- **Guidance Document** — a separate `.docx` with editorial impact and recommendation notes for each report section
- **Security Audit** — see [[Security Audit]]

### 5 · Generate

Each selected section runs against the live API, with overall progress, the current operation, and a running list of completed work.

![Generating report](images/09-generating.png)

A run can be cancelled at any point.

### 6 · Done

The completion screen shows how many sections ran and how many API calls that took, lists every artefact produced, and links straight to them.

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
| **Jamf Pro** | The save path set in [[Preferences]] if it exists and is writable, else `~/Desktop/JamfReport`, else `~/Documents/JamfReport` (`ReportOutputLocator`) |
| **Microsoft Intune** | `~/Desktop/IntuneReport`, falling back to `~/Documents/IntuneReport` |
| **Iru** | `~/Desktop/IruReport`, falling back to `~/Documents/IruReport` |
| **Agents** | The agent's own save folder if set, else `~/Desktop/AgentReports/<Agent Name>` — see [[Automated Reports]] |

Filenames are timestamped, e.g. `iru_report_20260922_183456.html`, so runs never overwrite each other — which is what makes [[Comparing Reports]] useful.
