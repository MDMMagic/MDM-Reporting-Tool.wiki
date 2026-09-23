# MDM Reporting Tool

A native macOS (SwiftUI) app that connects to your MDM platform's API and generates polished, branded, exportable audit reports — for **Jamf Pro**, **Microsoft Intune**, and **Iru** — from a single guided workflow.

Rather than clicking through each MDM console to piece together a configuration snapshot, you pick a platform, authenticate, choose your sections, and the tool pulls everything over the API and renders it into a self-contained interactive HTML report — optionally with a PDF or DOCX alongside.

![Choose your MDM](images/01-mdm-selection.png)

> **Internal edition.** This wiki documents the direct-distribution build (`au.mdmmagic.MDMReportingTool`), which includes the licensing service and the Cloudflare activation worker.

---

## Highlights

| | |
|---|---|
| **Three MDM platforms** | Jamf Pro (51 sections), Microsoft Intune via Graph (21 sections), Iru (15 sections) |
| **Branded HTML reports** | Interactive, filterable, collapsible, light/dark, printable — one self-contained file |
| **Export formats** | HTML, HTML + PDF, HTML + DOCX |
| **Guidance document** | Optional companion `.docx` with Findings / Impact / Details / Recommendations per section |
| **Security compliance** | Fleet-wide FileVault, Gatekeeper, SIP, firewall and other security settings, plus XProtect definitions compared with Apple's latest releases |
| **Security audit** | Jamf Compliance Benchmarks checked against the mSCP baselines the instance actually uses |
| **App version check** | Installed app versions across the fleet compared with the latest on Homebrew, with detection of profiles that enforce updates |
| **Scheduled agents** | Run reports unattended and deliver by email, webhook, or HTTP upload |
| **Report diffing** | Compare two saved HTML reports and see exactly what changed |
| **Credential safety** | Everything sensitive lives in the macOS Keychain, with saved server profiles for quick reconnects |
| **Read-only and local** | Never writes to your MDM; no vendor backend, no telemetry. See the [[Security FAQ]] |
| **Permission preflight** | Verifies all 19 required Jamf read privileges before a run starts |

---

## Where to start

| Page | What's on it |
|---|---|
| **[[Getting Started]]** | Requirements, installing the app, and a full walkthrough of the workflow |
| **[[Connecting to Jamf Pro]]** | Auth methods, saved servers, required privileges |
| **[[Connecting to Microsoft Intune]]** | Entra app registration and Graph scopes |
| **[[Connecting to Iru]]** | Tenant subdomain and API token |
| **[[Report Sections]]** | Everything each platform can report on |
| **[[The HTML Report]]** | What the generated report looks like and what it can do |
| **[[Security Audit]]** | The Jamf Compliance Benchmarks / mSCP audit pass |
| **[[Application Version Check]]** | Installed versions compared with Homebrew, and update enforcement |
| **[[Automated Reports]]** | Scheduled agents and delivery options |
| **[[Comparing Reports]]** | Diffing two reports |
| **[[Preferences]]** | Appearance, branding, save paths |
| **[[Troubleshooting]]** | Diagnostics, debug mode, common failures |
| **[[Licensing]]** | What works without a licence, activation, and the Cloudflare worker |
| **[[Security FAQ]]** | Answers for security teams approving the tool: TLS, storage, access, tokens |
