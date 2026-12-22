# Report Sections

Every section is opt-in, and all are selected by default (except sections marked *Coming Soon*, which can't be selected yet). Sections are grouped by area, with **Select All** / **Select None** across the lot and a **Clear** per group. The **Customise Report** panel overrides the report title and footer for this run only, and can add a customer logo to the report's top banner.

> Once the 7-day free trial has ended, reports need a licence. Without one, only the sample demo report is available. See [[Licensing]].

> For the Jamf Pro privileges each section needs, see [Jamf Integration Reference](Jamf-Integration-Reference#privileges-by-section).

![Select report sections](images/07-jamf-sections.png)

<p align="center">
  <img src="images/12-intune-sections.png" alt="Intune sections (before 1.1.0)" width="49%">
  <img src="images/14-iru-sections.png" alt="Iru sections" width="49%">
</p>

---

## Secrets are redacted

Reports get emailed, attached to tickets and shared with customers, so anything that would grant access is removed before it's rendered. Redacted values show as `[REDACTED]`.

| Where | What's redacted |
|---|---|
| **Configuration profile XML and `.mobileconfig` downloads** (Jamf macOS and mobile profiles, Intune custom profiles, Iru custom profiles) | Passwords, shared secrets, pre-shared keys, SCEP challenges, tokens, API and licence keys, PINs, and the contents of PKCS#12 and PEM certificate identity payloads. The downloaded profile is still a valid plist, but its secrets are placeholders, so don't deploy it. |
| **Script bodies** (Jamf scripts and extension attributes, Intune shell scripts and custom attributes, Iru custom scripts and custom app install scripts) | Likely hard-coded credentials: `Authorization` headers and bearer tokens, `curl -u user:pass`, assignments like `API_TOKEN="…"` or `password=…`, password flags, `security`, `dscl` and `networksetup` passwords, and `<key>Password</key>` values in embedded plists |
| **Jamf SSO Failover** | The failover URL's query string, which carries the failover key |
| **Iru Blueprints** | Enrollment codes, which let anyone enroll a device into the blueprint |
| **Iru Custom Apps** | Signed download URLs. The package links to the item in the Iru console instead |

Script redaction is heuristic, so review scripts before sharing a report. Variables, command substitutions and paths are left alone, because they can't be a literal secret.

## Incomplete data

Listings are paged, and there's a safety limit on how many pages the app reads for each one: 500 for Jamf Pro, 100 for Intune and Iru. If a listing is longer, or a fetch fails, the report never presents what it has as complete:

- An **Incomplete data** banner at the top of the report names each listing that couldn't be read in full.
- Sections built from a failed or partial fetch show a warning, or **Couldn't verify** for analysis results. An empty table under one of these warnings doesn't mean nothing was found.
- The completion screen and any webhook summary say the report is incomplete.

---

## Jamf Pro — 75 sections

> **New in 1.1.0:** SSO Flow Protocols, Directory Cache Sync Status and Mass Action Logs.

> With the Platform API sign-in, **API Integrations**, **API Roles** and **LAPS Settings** need an extra Pro / Classic sign-in, because the Platform API doesn't offer them. They can't be ticked until you add one. See [Connecting to Jamf Pro](Connecting-to-Jamf-Pro#pro--classic-sign-in-for-the-remaining-sections).

### ⚙️ Settings (29)

| | | |
|---|---|---|
| Jamf Pro Version | Basic Jamf Pro Info | Cloud Instance Type |
| Inventory Information | Device Communication Settings | Computer Management Check-In |
| Reenrollment Settings | Onboarding Status | Log Flushing Settings |
| Accounts | API Integrations | API Roles |
| SSO Settings | SSO Failover Settings | SMTP Server Settings |
| LAPS Settings | APNs Certificate *(coming soon)* | Volume Purchasing Locations |
| Categories | Departments | Buildings |
| Sites | Distribution Points | Network Segments |
| Webhooks | User Extension Attributes | Disk Encryption Configurations |
| SSO Flow Protocols | Directory Cache Sync Status | |

**SSO Flow Protocols** shows which SSO protocol (SAML, OIDC or none) protects end-user enrollment, macOS Self Service and iOS Self Service+. It needs Jamf Pro 11.35 or later. **Directory Cache Sync Status** shows the state of the directory (LDAP or cloud identity provider) cache sync, when it started and its current step. It needs Jamf Pro 11.34 or later. On older servers both say they aren't available, rather than showing an error.

### 🖥️ Computers (12)

| | | |
|---|---|---|
| Policies | Configuration Profiles | Scripts |
| Packages | Mac Applications | Computer Extension Attributes |
| Smart Computer Groups | Static Computer Groups | Computer Advanced Searches |
| Computer Prestages | Patch Management | Restricted Software |

### 📱 Mobile Devices (7)

| | | |
|---|---|---|
| Mobile Configuration Profiles | Mobile Device Apps | Mobile Device Extension Attributes |
| Smart Mobile Device Groups | Static Mobile Device Groups | Mobile Advanced Searches |
| Mobile Device Prestages | | |

### ☁️ Jamf Platform (1)

**Platform Blueprints** lists the Blueprints in your Jamf Platform environment, with their deployment status and the device groups they're scoped to. If you signed in with an Environment ID it uses the same credentials. Otherwise ticking it asks for Jamf Platform API credentials. See [Connecting to Jamf Pro](Connecting-to-Jamf-Pro#platform-blueprints).

### 🔒 Security (3)

**Security Compliance** checks every managed Mac's security settings in inventory and shows how many pass, fail or aren't reported for each:

| | | |
|---|---|---|
| FileVault Enabled | Gatekeeper Enforced | System Integrity Protection |
| Firewall Enabled | Activation Lock Enabled | Recovery Lock Enabled |
| Remote Desktop Disabled | Auto Login Disabled | Bootstrap Token Allowed |
| Secure Boot (Full Security) | External Boot Disallowed | |

It also includes **XProtect Definitions**, which compares each Mac's XProtect version with the three most recent versions in Apple's software update catalog. Apple releases XProtect updates gradually, so any of the three latest counts as up to date. If Apple's catalog can't be reached, the rest of the section still renders.

Two more checks look at deployed macOS configuration profiles instead of device inventory, because Jamf doesn't report these settings per Mac:

| Check | Result |
|---|---|
| **Login Banner** | **Configured** if a deployed profile sets a login window banner (`LoginwindowText`), with the profile names. Otherwise **Not Configured**. Most compliance frameworks (CIS, STIG) require one. |
| **Password Hint** | **Disabled** if a deployed profile sets `RetriesUntilHint` to 0, **Enabled** if one sets it above 0, otherwise **Not Configured**. |

Both read the `com.apple.loginwindow` settings, whether they're set with Jamf's **Login Window** payload or an **Application & Custom Settings** payload for that domain. A profile counts as deployed if it has a scope or if a Computer PreStage installs it.

If some inventory pages or profiles can't be fetched, the section says so, so you know the totals are incomplete. A partial inventory scan is never shown as **Up to Date** for XProtect.

This section is separate from the optional [[Security Audit]], which reports on Jamf's Compliance Benchmarks.

**macOS Update Currency** compares the macOS versions on your managed Macs with the current macOS releases published by the [SOFA feed](https://sofafeed.macadmins.io). It shows a reference table of the latest releases, then a breakdown of your fleet by macOS version, so you can see how many Macs are behind. If the SOFA feed can't be reached, the fleet breakdown is still shown.

**Mass Action Logs** lists the 100 most recent mass actions (delete, wipe, lock, unmanage): who ran each one, on what, and the outcome. It needs Jamf Pro 11.34 or later.

### 🔍 Analysis (3)

Derived sections that cross-reference objects against each other rather than listing inventory.

| Section | Shows |
|---|---|
| Policy Relationships | What each policy actually touches: scripts, packages, and groups |
| Policies with Event Triggers | Policies driven by login, network state change, startup or enrollment complete triggers, in one place |
| Jamf Connect & Protect Deployment | Jamf Connect and Jamf Protect deployment posture, matched from configuration profile names |

### 🗑️ Unused (20)

Clean-up findings: objects that nothing references, that have no scope, or that can't match anything. This is where most of the clean-up value is. Every row links straight to the object in Jamf Pro.

In the section picker and in the report, these are split into **Settings**, **Computers** and **Mobile Devices**. Each part is only available when at least one section from the matching main group (⚙️ Settings, 🖥️ Computers or 📱 Mobile Devices) is selected. Otherwise its rows show **Needs *group* selected** and can't be ticked.

> The report shows a warning at the top of this group: an item that isn't linked to anything in Jamf Pro might still be used by a third-party integration. Check before you delete anything.

#### ⚙️ Settings

| Section | Finds |
|---|---|
| Organizational Data Not Linked | Buildings, departments, categories and network segments that nothing references (see below) |

#### 🖥️ Computers

| Section | Finds |
|---|---|
| Scripts Not Linked | Scripts not referenced by any policy |
| Packages Not Linked | Packages not referenced by any policy or prestage, listed with their size so you can see what reclaiming them is worth |
| Computer Groups Not Linked | Groups not used in any policy or configuration profile scope or exclusion, and not used as a criterion by another smart group |
| Computer Extension Attributes Not Linked | Computer EAs whose names appear in no smart group or advanced search criteria |
| Policies Not Linked | Policies that are disabled or have no scope, so they can never run as configured |
| Configuration Profiles Not Linked | macOS profiles with no scope that no Computer PreStage installs, so they deploy to nothing |
| Empty Static Computer Groups Not Linked | Static computer groups with no members. Anything scoped only to one of these reaches no devices, even though the group counts as "in use" |
| Smart Computer Groups with No Criteria | Computer smart groups with no criteria configured |
| Mac Advanced Searches with No Criteria | Computer advanced searches with no criteria configured |
| Mac Applications Not Linked | App Store apps assigned through Jamf (Mac Apps) with no scope |
| Mac Dock Items Not Linked | Dock items not referenced by any policy's Dock Items payload |
| Mac Restricted Software Not Linked | Restricted software entries that apply to nothing |

#### 📱 Mobile Devices

| Section | Finds |
|---|---|
| Mobile Apps Not Linked | Mobile device apps with no scope |
| Mobile Configuration Profiles Not Linked | Mobile configuration profiles with no scope |
| Mobile Device Groups Not Linked | Smart and static mobile device groups not used in any mobile app or mobile configuration profile scope or exclusion, and not used as a criterion by another smart group |
| Mobile Device Extension Attributes Not Linked | Mobile device EAs whose names appear in no smart group or advanced search criteria |
| Empty Static Mobile Device Groups Not Linked | Static mobile device groups with no members |
| Smart Mobile Device Groups with No Criteria | Mobile device smart groups with no criteria configured |
| Mobile Advanced Searches with No Criteria | Mobile device advanced searches with no criteria configured |

**What counts as scoped.** A policy, profile or app targeted only by building, department, or LDAP user or user group still deploys, so it isn't flagged. Only objects with no targets at all are flagged. A macOS configuration profile that a Computer PreStage installs (its **Installed Profiles** list) is treated as linked even with no scope of its own.

**Organizational Data Not Linked** treats an item as linked when:

- **Buildings / departments:** a Mac is assigned to it, a network segment overrides to it, or any policy, profile, app or restricted software targets or excludes it. Mobile device assignments aren't checked, because Jamf Pro has no bulk API for them. A building or department used only by mobile devices can therefore show up here, so check it before you delete it.
- **Categories:** a policy, configuration profile, Mac app, mobile app, mobile profile, script or package uses it. Categories used only by printers or patch titles aren't checked, so they can show up here too.
- **Network segments:** the segment overrides to a real building or department, or it's used as a scope limitation or exclusion.

**Empty static groups.** A group's member count is read from the Jamf Pro API, falling back to the Classic API. If neither reports it, the group is treated as unknown, not empty, and the section is marked as incomplete.

**Incomplete data.** If any of the lists these sections are built from can't be fetched (a network error or a missing privilege, for example), the affected results are marked **Couldn't verify** and the report names what's missing. An empty table then doesn't mean nothing is unused, and items listed may actually be in use, so don't delete anything based on it. If an individual policy, profile or app can't be read, it's shown as an error row, never as a row with a blank scope.

---

### Optional Jamf add-ons

These aren't section checkboxes. They're chosen on their own screens after the sections step and appear in the report as extra sections:

| Add-on | See |
|---|---|
| Application Version Check | [[Application Version Check]] |
| Security Audit | [[Security Audit]] |
| Guidance Document (separate `.docx`) | Coming soon. See [The HTML Report](The-HTML-Report#guidance-document) |

---

## Microsoft Intune — 45 sections

> **New in 1.1.0:** Windows, Android and Linux, and nine more tenant and app sections. Before the sections, **Select Intune Platforms** lets you choose **macOS**, **iOS / iPadOS**, **Windows**, **Android** and **Linux**. Only the sections for the platforms you pick are shown and run. Tenant, Apps and Analysis sections are always available. All platforms are selected by default.

### 🏢 Tenant (14)

| | | |
|---|---|---|
| Tenant Status | Roles | Apple VPP Tokens |
| Apple MDM Push Certificate *(coming soon)* | Enrollment Program Tokens | Enrollment Types |
| Assignment Filters | Device Clean-up Rules | Scope Tags |
| Role Assignments | Terms and Conditions | Device Categories |
| Notification Message Templates | Connectors & Partners | |

**Tenant Status** now also counts Windows and Android devices.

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

### 🪟 Windows (7)

| | | |
|---|---|---|
| Windows Configuration Profiles | Windows Compliance Policies | Windows Update Policies |
| Windows Scripts & Remediations | Windows Autopilot Profiles | Windows Apps |
| Windows Administrative Templates (ADMX) | | |

### 🤖 Android (5)

| | | |
|---|---|---|
| Android Configuration Profiles | Android Compliance Policies | Android Apps |
| Managed Google Play Connection | Android Enrollment Profiles | |

### 🐧 Linux (2)

| | |
|---|---|
| Linux Configuration Profiles | Linux Compliance Policies |

### 📦 Apps (5)

| | | |
|---|---|---|
| App Categories | App Protection Policies | eBooks |
| App Configuration Policies | Policy Sets | |

### 🔍 Analysis (2)

| Section | Shows |
|---|---|
| Unassigned Resources | Configuration profiles (including Settings Catalog), compliance policies, apps, scripts and other resources that reach no device or user: no assignments, or only exclusions. Covers the platforms you selected, including Windows remediations, Autopilot, update and ADMX profiles, Linux compliance policies and app configuration policies. Each row links to the item in the Intune admin centre |
| Expiring Credentials | The Apple MDM push certificate, VPP tokens and enrolment program (ADE) tokens that expire within 60 days or have already expired, in one table, soonest first |

If one of the lists can't be fetched, both sections show a warning naming what's missing, so an empty table isn't mistaken for a clean result. Microsoft Graph only returns the Apple MDM push certificate to a signed-in user, not to an app registration, so **Expiring Credentials** will usually list it as missing. Check its expiry in the Intune admin centre under **Devices → Enrollment → Apple → MDM Push Certificate**.

**Unassigned Resources** leaves out items that are unassigned by design: VPP and Apple Business Manager store apps (they appear automatically when licences are bought) and the managed-app entries Intune creates for App Protection, and Microsoft's built-in Windows remediations. Platforms you didn't select are left out. If Graph returns an item without its assignment data, it's listed separately as unchecked rather than called unassigned.

**Other Intune changes worth knowing:**

- **Enrollment Types** has a **Restrictions** column. Click a row to see its per-platform restrictions (platform and personal devices allowed or blocked) and any device limit per user. Built-in defaults show **Default** as their created date.
- **Enrollment Program Tokens** now show a real status (**valid**, **expiring** within 30 days, **expired** or **error**), worked out from the token's expiry date and last sync error.
- **macOS and iOS Compliance Policies** have a **Scheduled Actions** column: the number of non-compliance actions (block, notify, retire and so on), with the action types in a tooltip. If Graph won't return them, the column shows a dash, not 0.
- **App Protection Policies** also lists Windows Information Protection policies, labelled in the **Type** column, but doesn't include them in the count.
- **Tenant Status** reports an error, rather than an empty tenant, if nothing could be fetched.
- Dates across Intune sections are shown as `dd/MM/yyyy @ HH:mm` in the Mac's local time zone, the same as the Jamf Pro and Iru reports.

> **APNs Certificate** (Jamf Pro) and **Apple MDM Push Certificate** (Intune) are marked *Coming Soon*. They're shown greyed out with an ⏳ and can't be ticked, and **Select All** and the group toggles skip them. Microsoft Graph doesn't return the Intune push certificate to an app registration (application permissions), so that section can't be filled in through the API yet.

> Sections marked *(deprecated)* reflect Microsoft's own deprecation of those Graph endpoints — they're kept so existing tenants still get the data while they have it.

---

## Iru — 17 sections

> **New in 1.1.0:** Licensing and Audit Log (Recent Events).

### 🏢 Tenant (6)

| | | |
|---|---|---|
| Integrations | Automated Device Enrollment Tokens | Directory Users |
| Self Service Categories | Licensing | Tags |

### 📚 Library (7)

| | | |
|---|---|---|
| Blueprints | Library Items | Custom Apps |
| Custom Profiles | Custom Scripts | Auto Apps (App Store) |
| In-House Apps | | |

### 💻 Devices (1)

- Devices

### 🛡️ Security (3)

| | | |
|---|---|---|
| Threat Detections | Vulnerabilities | Audit Log (Recent Events) |

**Threat Detections** includes threats that haven't been quarantined, since they're the ones that still need action. They're listed first, then quarantined, then released, newest first within each.

**Vulnerabilities** needs the Vulnerability Management add-on in your Iru plan. Without it, the section says so instead of showing an error.

**Audit Log (Recent Events)** lists the most recent audit events: when, the action, who did it, and what it changed. The log can be very long, so the report shows a recent window and says when older events exist.

**Licensing** (Tenant) shows your plan type, device limits and current device counts, and flags a tenant that's over its licence.

**Other Iru changes worth knowing:**

- Sections for features your tenant doesn't have (threats, vulnerabilities, tags, in-house apps, integrations, ADE and others) show a neutral **not available** note, not an error. See [Connecting to Iru](Connecting-to-Iru#features-your-plan-doesnt-include).
- **Blueprints** mask the enrollment code.
- **Devices** shows Lost Mode from its own status, separately from whether the device is reported missing.
- Missing values show as a dash, never `<null>` or a false ✗.
- Dates are shown as `dd/MM/yyyy @ HH:mm` in the Mac's local time zone.
- **Integrations** and **Auto Apps**: the Iru API has no list for these on some tenants. The sections now say so, instead of calling the feature unavailable. Auto Apps assigned to a blueprint still appear under **Library Items**, and ADE tokens have their own section.

---

## Fleet — 26 sections

*New in 1.1.0.* See [[Connecting to Fleet]]. Before the sections, **Select Fleet Platforms** narrows the report to the platforms you choose.

### 🏢 Instance (7)

| | | |
|---|---|---|
| Server Information | Authentication & SSO | Email, Webhooks & Integrations |
| Fleets (Teams) | Users & Invites | Audit Log |
| Certificate Authorities | | |

### 💻 Devices (5)

| | | |
|---|---|---|
| Fleet Overview | Hosts | Host Health Analysis |
| Labels | OS Versions | |

### 📋 Policies & Management (7)

| | | |
|---|---|---|
| Policies | Policy Health | Reports (Queries) |
| Scripts | Configuration Profiles | Custom Variables & Host Vitals |
| Recent MDM Commands | | |

### 🔐 MDM & Enrollment (3)

| | | |
|---|---|---|
| MDM Tokens & Certificates | MDM & OS Update Settings | Setup Experience |

### 📦 Software (4)

| | |
|---|---|
| Software | Vulnerable Software |
| Vulnerabilities (CVEs) | Software Deployment |

Things worth knowing:

- **Host Health Analysis** and **Policy Health** are derived: hosts that need attention and why, and policies that aren't doing their job.
- **MDM Tokens & Certificates** highlights renewal dates, because a lapsed APNs certificate or Apple Business token silently stops enrollment and management.
- **Audit Log** shows the most recent 500 events. Tokens, secrets and raw payloads are left out.
- **Software** and **Vulnerabilities (CVEs)** show the 1,000 most widespread items, and say so if there are more.
- **Recent MDM Commands** samples the most recently seen MDM-enrolled hosts, because Fleet only lists MDM commands per host.
- **Custom Variables & Host Vitals** lists names only, never values.
- Webhook URLs show only the host, because the path or query often carries a secret.
- Scripts, policies, reports and profiles are listed for the whole server and for each fleet (team), with where each applies. Older Fleet servers that call fleets "teams" are supported.
- **Server Information**, **Authentication & SSO**, **Email, Webhooks & Integrations** and **MDM & OS Update Settings** need an admin API user. See [[Connecting to Fleet]].

---

## Jamf School — 14 sections

*New in 1.1.0.* See [[Connecting to Jamf School]].

### 🏫 Instance (3)

| | | |
|---|---|---|
| Locations | Automated Device Enrollment | iBeacons |

### 📱 Devices (5)

| | | |
|---|---|---|
| Device Overview | Devices | Device Health Analysis |
| OS Versions | Device Groups | |

### 🧑‍🏫 Users & Classes (3)

| | | |
|---|---|---|
| Users | User Groups | Classes |

### 📦 Apps & Profiles (3)

| | | |
|---|---|---|
| Apps | Installed Apps | Configuration Profiles |
