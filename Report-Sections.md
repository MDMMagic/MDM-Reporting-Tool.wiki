# Report Sections

Every section is opt-in, and all are selected by default. Sections are grouped by area, with **Select All** / **Select None** across the lot and a **Clear** per group. The **Customise Report** panel overrides the report logo, title and footer for this run only.

> Without a licence, only the Jamf Pro **Settings** sections are available. See [[Licensing]].

![Select report sections](images/07-jamf-sections.png)

<p align="center">
  <img src="images/12-intune-sections.png" alt="Intune sections" width="49%">
  <img src="images/14-iru-sections.png" alt="Iru sections" width="49%">
</p>

---

## Jamf Pro — 61 sections

### ⚙️ Settings (24)

| | | |
|---|---|---|
| Jamf Pro Version | Basic Jamf Pro Info | Cloud Instance Type |
| Inventory Information | Device Communication Settings | Computer Management Check-In |
| Reenrollment Settings | Onboarding Status | Log Flushing Settings |
| Accounts | API Integrations | API Roles |
| SSO Settings | SSO Failover Settings | SMTP Server Settings |
| LAPS Settings | APNs Certificate | Volume Purchasing Locations |
| Categories | Departments | Buildings |
| Sites | Distribution Points | Network Segments |

### 🖥️ Computers (10)

| | | |
|---|---|---|
| Policies | Configuration Profiles | Scripts |
| Packages | Mac Applications | Computer Extension Attributes |
| Smart Computer Groups | Static Computer Groups | Computer Advanced Searches |
| Computer Prestages | | |

### 📱 Mobile Devices (7)

| | | |
|---|---|---|
| Mobile Configuration Profiles | Mobile Device Apps | Mobile Device Extension Attributes |
| Smart Mobile Device Groups | Static Mobile Device Groups | Mobile Advanced Searches |
| Mobile Device Prestages | | |

### 🔒 Security (1)

**Security Compliance** checks every managed Mac's security settings in inventory and shows how many pass, fail or aren't reported for each:

| | | |
|---|---|---|
| FileVault Enabled | Gatekeeper Enforced | System Integrity Protection |
| Firewall Enabled | Activation Lock Enabled | Recovery Lock Enabled |
| Remote Desktop Disabled | Auto Login Disabled | Bootstrap Token Allowed |
| Secure Boot (Full Security) | External Boot Disallowed | |

It also includes **XProtect Definitions**, which compares each Mac's XProtect version with the three most recent versions in Apple's software update catalog. Apple releases XProtect updates gradually, so any of the three latest counts as up to date. If Apple's catalog can't be reached, the rest of the section still renders.

This section is separate from the optional [[Security Audit]], which reports on Jamf's Compliance Benchmarks.

### 🔍 Analysis (3)

Derived sections that cross-reference objects against each other rather than listing inventory.

| Section | Shows |
|---|---|
| Policy Relationships | What each policy actually touches: scripts, packages, and groups |
| Policies with Event Triggers | Policies driven by login, network state, or startup triggers, in one place |
| Jamf Connect & Protect Deployment | Jamf Connect and Jamf Protect deployment posture, matched from configuration profile names |

### 🗑️ Unused (16)

Clean-up findings: objects that aren't referenced by anything, have no scope, or can't match anything. This is where most of the clean-up value is. Every row links straight to the object in Jamf Pro.

| Section | Finds |
|---|---|
| Unused Scripts | Scripts not referenced by any policy |
| Unused Packages | Packages not referenced by any policy or prestage, listed with their size so you can see what reclaiming them is worth |
| Unused Computer Groups | Groups not used in any policy or configuration profile scope or exclusion, and not used as a criterion by another smart group |
| Unused Mobile Device Groups | Smart and static mobile device groups not used in any mobile app or mobile configuration profile scope or exclusion, and not used as a criterion by another smart group |
| Unused Extension Attributes | Computer and mobile EAs whose names appear in no smart group or advanced search criteria |
| Disabled or Unscoped Policies | Policies that can never run as configured |
| Unscoped Configuration Profiles | macOS profiles with no scope, so they deploy to nothing |
| Unused Mobile Apps | Mobile device apps with no scope |
| Unused Mobile Configuration Profiles | Mobile configuration profiles with no scope |
| Mac Applications with No Scope | App Store apps assigned through Jamf (Mac Apps) with no scope |
| Mac Restricted Software with No Scope | Restricted software entries that apply to nothing |
| Mac Dock Items Not Linked | Dock items not referenced by any policy's Dock Items payload |
| Empty Static Groups | Static computer and mobile device groups with no members. Anything scoped only to one of these reaches no devices, even though the group counts as "in use" |
| Smart Groups with No Criteria | Computer and mobile smart groups with no criteria configured |
| Advanced Searches with No Criteria | Computer and mobile advanced searches with no criteria configured |
| Organizational Data Not Linked | Buildings, departments, categories and network segments that nothing references (see below) |

**What counts as scoped.** A policy, profile or app targeted only by building, department, or LDAP user or user group still deploys, so it isn't flagged. Only objects with no targets at all are flagged.

**Organizational Data Not Linked** treats an item as linked when:

- **Buildings / departments:** a Mac is assigned to it, a network segment overrides to it, or any policy, profile, app or restricted software targets or excludes it. Mobile device assignments aren't checked, because Jamf Pro has no bulk API for them. A building or department used only by mobile devices can therefore show up here, so check it before you delete it.
- **Categories:** a policy, configuration profile, Mac app, mobile app or mobile profile uses it. Categories used only by packages, scripts, printers or patch titles aren't checked, so they can show up here too.
- **Network segments:** the segment overrides to a real building or department, or it's used as a scope limitation or exclusion.

---

### Optional Jamf add-ons

These aren't section checkboxes. They're chosen on their own screens after the sections step and appear in the report as extra sections:

| Add-on | See |
|---|---|
| Application Version Check | [[Application Version Check]] |
| Security Audit | [[Security Audit]] |
| Guidance Document (separate `.docx`) | [The HTML Report](The-HTML-Report#guidance-document) |

---

## Microsoft Intune — 21 sections

### 🏢 Tenant (8)

| | | |
|---|---|---|
| Tenant Status | Roles | Apple VPP Tokens |
| Apple MDM Push Certificate | Enrollment Program Tokens | Enrollment Types |
| Assignment Filters | Device Clean-up Rules | |

### 🍎 macOS (6)

| | | |
|---|---|---|
| macOS Configuration Profiles | macOS Compliance Policies | macOS Scripts |
| macOS Custom Attributes | macOS Apps | macOS Updates (deprecated) |

### 📱 iOS (4)

| | |
|---|---|
| iOS Configuration Profiles | iOS Compliance Policies |
| iOS Apps | iOS Update Policies (deprecated) |

### 📦 Apps (3)

| | | |
|---|---|---|
| App Categories | App Protection Policies | eBooks |

> Sections marked *(deprecated)* reflect Microsoft's own deprecation of those Graph endpoints — they're kept so existing tenants still get the data while they have it.

---

## Iru — 15 sections

### 🏢 Tenant (5)

| | | |
|---|---|---|
| Integrations | Automated Device Enrollment Tokens | Directory Users |
| Self Service Categories | Tags | |

### 📚 Library (7)

| | | |
|---|---|---|
| Blueprints | Library Items | Custom Apps |
| Custom Profiles | Custom Scripts | Auto Apps (App Store) |
| In-House Apps | | |

### 💻 Devices (1)

- Devices

### 🛡️ Security (2)

| | |
|---|---|
| Threat Detections | Vulnerabilities |
