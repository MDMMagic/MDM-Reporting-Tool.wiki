# MDM Reporting Tool

A native macOS (SwiftUI) app that connects to your MDM platform's API and generates polished, branded, exportable audit reports — for **Jamf Pro**, **Microsoft Intune**, and **Iru** — from a single guided six-step workflow.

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
| **Security audit** | Jamf Compliance Benchmarks checked against the mSCP baselines the instance actually uses |
| **Scheduled agents** | Run reports unattended and deliver by email, webhook, or HTTP upload |
| **Report diffing** | Compare two saved HTML reports and see exactly what changed |
| **Credential safety** | Everything sensitive lives in the macOS Keychain, with saved server profiles for quick reconnects |
| **Permission preflight** | Verifies all 19 required Jamf read privileges before a run starts |

---

## Where to start

| Page | What's on it |
|---|---|
| **[[Getting Started]]** | Requirements, building, and a full walkthrough of the six-step workflow |
| **[[Connecting to Jamf Pro]]** | Auth methods, saved servers, required privileges |
| **[[Connecting to Microsoft Intune]]** | Entra app registration and Graph scopes |
| **[[Connecting to Iru]]** | Tenant subdomain and API token |
| **[[Report Sections]]** | Everything each platform can report on |
| **[[The HTML Report]]** | What the generated report looks like and what it can do |
| **[[Security Audit]]** | The Jamf Compliance Benchmarks / mSCP audit pass |
| **[[Automated Reports]]** | Scheduled agents and delivery options |
| **[[Comparing Reports]]** | Diffing two reports |
| **[[Preferences]]** | Appearance, branding, save paths |
| **[[Troubleshooting]]** | Diagnostics, debug mode, common failures |
| **[[Licensing]]** | Activation and the Cloudflare worker |
| **[[Architecture]]** | Project structure and how the pieces fit together |
