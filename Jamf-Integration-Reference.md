# Jamf Integration Reference

How MDM Reporting Tool works with Jamf: which APIs and endpoints it reads, the privileges each report section needs, how it identifies itself, and how it keeps its load on Jamf Pro low. For Jamf administrators, security teams and Jamf.

## At a glance

| | |
|---|---|
| **Jamf products** | Jamf Pro (Jamf Cloud and on-premises). The Jamf Platform API, optionally, for the Platform Blueprints section. Jamf School isn't used |
| **APIs** | Jamf Pro API (`/api`), Classic API (`/JSSResource`, JSON), Jamf Platform API (`https://{region}.api.jamfcloud.com`) |
| **Access** | **Read-only.** Apart from getting, keeping alive and invalidating its own token, every request is a `GET`. The app can't change anything in Jamf Pro |
| **Authentication** | Jamf Pro API client (client credentials, recommended) or a Jamf Pro user account (basic auth to get a bearer token). A Jamf Platform API client for Platform Blueprints |
| **Installed on Jamf Pro** | Nothing. No plug-ins, scripts, extension attributes or webhooks |
| **Runs** | When someone generates a report, or on an [automated report](Automated-Reports) schedule they set (at most hourly) |
| **Data** | Kept on the Mac that runs the report. Nothing is sent to MDM Magic. See the [[Security FAQ]] |

## User-Agent

Every request to Jamf Pro and to the Jamf Platform API carries the User-Agent `MDM-Reporting-Tool/<version>`, for example `MDM-Reporting-Tool/1.0.6`. Use it to find the app's traffic in Jamf Pro access logs, proxy logs or a web application firewall.

## Load on Jamf Pro

The app follows Jamf's API scalability best practices:
- **One token per run.** It signs in once, keeps the token alive during long runs (`/api/v1/auth/keep-alive`) and invalidates it when the run finishes.
- **Paged lists.** Lists and inventory are read in pages, with the `section` parameter on inventory requests so only the parts of each record a section needs are returned. Each listing stops at a safety limit of 500 pages.
- **Few requests at once.** Inventory pages are read at most 4 at a time.
- **Back-off on busy servers.** HTTP 429, 503 and 504 responses are retried up to three times, waiting as long as the server's `Retry-After` header asks, up to 30 seconds.
- **Timeouts.** Each request times out after 30 seconds.
- **Nothing in the background** apart from automated reports that someone has scheduled.

## Endpoints

All requests are `GET` unless marked otherwise.

### Sign-in

| Method | Endpoint |
|---|---|
| POST | `/api/oauth/token` (API client) or `/api/v1/auth/token` (user account) |
| POST | `/api/v1/auth/keep-alive`, `/api/v1/auth/invalidate-token` |
| GET | `/api/v1/api-integrations`, `/api/v1/api-roles` (API client: reading its own privileges), `/api/v1/accounts` and `/JSSResource/accounts/userid/{id}` (user account: reading its own privileges) |

### Jamf Pro API

| Endpoint | Used for |
|---|---|
| `/api/v1/jamf-pro-version`, `/api/v2/jamf-pro-information`, `/api/v1/cloud-information`, `/api/v1/inventory-information` | Version, basic info, cloud instance type, inventory information |
| `/api/v1/accounts`, `/api/v1/api-integrations`, `/api/v1/api-roles` | Accounts, API integrations, API roles |
| `/api/v1/buildings`, `/api/v1/categories`, `/api/v1/departments`, `/api/v1/sites`, `/api/v1/volume-purchasing-locations`, `/api/v1/distribution-points` | Organisational data and infrastructure |
| `/api/v3/check-in`, `/api/v1/device-communication-settings`, `/api/v1/reenrollment`, `/api/v1/onboarding`, `/api/v1/log-flushing` | Management settings |
| `/api/v2/smtp-server`, `/api/v3/sso`, `/api/v1/sso/failover`, `/api/v2/local-admin-password/settings` | SMTP, SSO and LAPS settings |
| `/api/v1/computer-extension-attributes`, `/api/v1/mobile-device-extension-attributes` | Extension attributes |
| `/api/v1/policies`, `/api/v1/packages`, `/api/v1/scripts` | Policies, packages and scripts |
| `/api/v3/computer-groups/smart-groups`, `/api/v3/computer-groups/static-groups` (and `/{id}`) | Computer groups |
| `/api/v2/mobile-device-groups/smart-groups`, `/api/v2/mobile-device-groups/static-groups` (and `/{id}`) | Mobile device groups |
| `/api/v1/advanced-mobile-device-searches` (and `/{id}`) | Mobile advanced searches |
| `/api/v3/computer-prestages` (falls back to `/api/v2/computer-prestages`), `/api/v2/computer-prestages/scope`, `/api/v2/computer-prestages/{id}/scope` | Computer PreStages |
| `/api/v3/mobile-device-prestages` (falls back to `/api/v2/mobile-device-prestages`) | Mobile device PreStages |
| `/api/v2/patch-software-title-configurations` | Patch Management |
| `/api/v4/computers-inventory?section=…` | Security Compliance, macOS Update Currency, Application Version Check, Security Audit |

### Classic API

| Endpoint | Used for |
|---|---|
| `/JSSResource/activationcode` | Jamf Pro Version |
| `/JSSResource/policies` (and `/id/{id}`) | Policies, and the Analysis and Unused sections |
| `/JSSResource/osxconfigurationprofiles`, `/JSSResource/mobiledeviceconfigurationprofiles` (and `/id/{id}`) | Configuration profiles |
| `/JSSResource/macapplications`, `/JSSResource/mobiledeviceapplications` (and `/id/{id}`) | Mac and mobile device apps |
| `/JSSResource/advancedcomputersearches`, `/JSSResource/advancedmobiledevicesearches` (and `/id/{id}`) | Advanced searches |
| `/JSSResource/computergroups/id/{id}`, `/JSSResource/mobiledevicegroups` (and `/id/{id}`) | Group details for the Unused sections |
| `/JSSResource/restrictedsoftware`, `/JSSResource/diskencryptionconfigurations` (and `/id/{id}`) | Restricted software, disk encryption |
| `/JSSResource/networksegments` (and `/id/{id}`), `/JSSResource/dockitems`, `/JSSResource/userextensionattributes`, `/JSSResource/webhooks` | Network segments, dock items, user extension attributes, webhooks |

### Jamf Platform API (optional)

| Method | Endpoint |
|---|---|
| POST | `/auth/token` (client credentials; every request also sends `X-Environment-Id`) |
| GET | `/blueprints/v1/blueprints`, `/blueprints/v1/blueprints/{id}`, `/device-groups/v1/device-groups` |

## Privileges by section

All privileges are **Read** privileges. Sections that need no privilege work for any account that can sign in. A combined list to paste into an API role is on [Connecting to Jamf Pro](Connecting-to-Jamf-Pro#a-read-only-api-role-for-every-section).

### ⚙️ Settings

| Section | Privileges |
|---|---|
| Jamf Pro Version | Read Activation Code (for the licence details). The version itself needs none |
| Basic Jamf Pro Info, Cloud Instance Type, Inventory Information | None |
| Device Communication Settings | Read Automatically Renew MDM Profile Settings |
| Computer Management Check-In | Read Computer Check-In |
| Reenrollment Settings | Read Re-enrollment |
| Onboarding Status | Read Onboarding Configuration |
| Log Flushing Settings | Read Retention Policy |
| Accounts | Read Accounts |
| API Integrations / API Roles | Read API Integrations / Read API Roles |
| SSO Settings, SSO Failover Settings | Read SSO Settings |
| SMTP Server Settings | Read SMTP Server |
| LAPS Settings | Read Local Admin Password Settings |
| Volume Purchasing Locations | Read Volume Purchasing Locations |
| Categories, Departments, Buildings, Sites | Read Categories, Read Departments, Read Buildings, Read Sites |
| Distribution Points | Read Distribution Points |
| Network Segments | Read Network Segments |
| Webhooks | Read Webhooks |
| User Extension Attributes | Read User Extension Attributes |
| Disk Encryption Configurations | Read Disk Encryption Configurations |

### 🖥️ Computers

| Section | Privileges |
|---|---|
| Policies | Read Policies |
| Configuration Profiles | Read macOS Configuration Profiles |
| Scripts / Packages | Read Scripts / Read Packages |
| Mac Applications | Read Mac Applications |
| Computer Extension Attributes | Read Computer Extension Attributes |
| Smart / Static Computer Groups | Read Smart Computer Groups / Read Static Computer Groups |
| Computer Advanced Searches | Read Advanced Computer Searches |
| Computer Prestages | Read Computer PreStage Enrollments, plus Read Packages and Read macOS Configuration Profiles for the packages and profiles they install |
| Patch Management | Read Patch Management Software Titles |
| Restricted Software | Read Restricted Software |

### 📱 Mobile Devices

| Section | Privileges |
|---|---|
| Mobile Configuration Profiles | Read iOS Configuration Profiles |
| Mobile Device Apps | Read Mobile Device Apps |
| Mobile Device Extension Attributes | Read Mobile Device Extension Attributes |
| Smart / Static Mobile Device Groups | Read Smart Mobile Device Groups / Read Static Mobile Device Groups |
| Mobile Advanced Searches | Read Advanced Mobile Device Searches |
| Mobile Device Prestages | Read Mobile Device PreStage Enrollments |

### ☁️ Jamf Platform, 🔒 Security, 🔍 Analysis and 🗑️ Unused

| Section | Privileges |
|---|---|
| Platform Blueprints | A Jamf Platform API client with read access to Blueprints and device groups. No Jamf Pro privilege |
| Security Compliance | Read Computers, Read macOS Configuration Profiles, Read Computer PreStage Enrollments |
| macOS Update Currency | Read Computers |
| Analysis sections | Read Policies, Read macOS Configuration Profiles, Read Scripts, Read Packages, Read Smart and Static Computer Groups |
| Unused sections | Read access to everything each section checks against: policies, macOS and iOS configuration profiles, scripts, packages, smart and static computer and mobile device groups, advanced computer and mobile device searches, Mac and mobile device apps, dock items, restricted software, computer and mobile device extension attributes, buildings, departments, categories, network segments and PreStages, plus Read Computers for building and department assignments |
| [[Application Version Check]] | Read Computers |
| [[Security Audit]] | Read Computers, Read Computer Extension Attributes |

Jamf sometimes renames privileges between versions. If a name doesn't match exactly, pick the nearest one, and check Jamf's [privileges and deprecations](https://developer.jamf.com/jamf-pro/docs/privileges-and-deprecations) article for your version.

## Related
- [[Connecting to Jamf Pro]]: signing in, saved servers and the permission check
- [[Security FAQ]]: TLS, storage, tokens and every network connection
