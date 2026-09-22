# Report Sections

Every section is opt-in. Sections are grouped by area, with **Select All** / **Select None** across the lot and a **Clear** per group. The **Customise Report** panel overrides the report title and footer for this run only.

![Select report sections](images/07-jamf-sections.png)

<p align="center">
  <img src="images/12-intune-sections.png" alt="Intune sections" width="49%">
  <img src="images/14-iru-sections.png" alt="Iru sections" width="49%">
</p>

Sections map one-to-one onto files in `MDM_Reporting_Tool/Reporting/Sections/`, so adding one is self-contained — see [[Architecture]].

---

## Jamf Pro — 51 sections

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

### 🖥 Computers (10)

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

- Security Compliance

### 🔍 Analysis (9)

Derived sections — these cross-reference objects against each other rather than dumping inventory, which is where most of the clean-up value is.

| Section | Finds |
|---|---|
| Unused Scripts | Scripts not referenced by any policy — listed with their last-modified date |
| Unused Packages | Packages not referenced by any policy or prestage — listed with their size, so you can see what reclaiming them is worth |
| Unused Computer Groups | Groups not used in any policy scope or exclusion, and not scoped to any configuration profile |
| Unused Extension Attributes | Computer and mobile EAs whose names appear in no smart group or advanced search criteria |
| Unscoped Configuration Profiles | Profiles with no scope — deployed to nothing |
| Disabled or Unscoped Policies | Policies that can never run as configured |
| Policies with Event Triggers | Policies driven by login, network state, or startup triggers, in one place |
| Policy Relationships | What each policy actually touches — scripts, packages, and groups |
| Jamf Connect & Protect Deployment | Jamf Connect and Jamf Protect deployment posture, matched from configuration profile names |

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
