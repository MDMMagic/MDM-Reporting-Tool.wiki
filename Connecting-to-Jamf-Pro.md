# Connecting to Jamf Pro

![Jamf Pro authentication](images/02-jamf-auth.png)

## Server URL

Accepts either a bare instance name (`your-instance`) or a full URL (`https://your-instance.jamfcloud.com`). A URL entered with `http://` is changed to `https://`, so credentials and tokens are never sent unencrypted.

You can paste a URL copied from the browser. Trailing slashes, `index.html`, query strings and Jamf page or API paths (such as `/computers.html`, `/view/…`, `/api/…` or `/JSSResource/…`) are removed. A port and an on-premises context path are kept:

| You enter | Used as |
|---|---|
| `acme` | `https://acme.jamfcloud.com` |
| `https://acme.jamfcloud.com/computers.html?id=12` | `https://acme.jamfcloud.com` |
| `jamf.example.com:8443` | `https://jamf.example.com:8443` |
| `https://jamf.example.com:8443/jamf/api/v1/…` | `https://jamf.example.com:8443/jamf` |

## How the app signs in

> **Changed in 1.1.0:** Jamf Pro is now read through the **Jamf Platform API** by default. The sign-in screen asks for a Jamf Account integration's client credentials, not a Jamf Pro username and password. A Jamf Pro (Pro / Classic) sign-in is still used, but only for the few sections the Platform API can't read, and only if you select one of them.

| Sign-in | What it's for | Where you enter it |
|---|---|---|
| **Platform API** (main) | Almost every section. Requests go to the regional gateway, `us.api.jamfcloud.com`, `eu.api.jamfcloud.com` or `apac.api.jamfcloud.com` | The Jamf Pro sign-in screen |
| **Pro / Classic** (extra, optional) | **API Integrations**, **API Roles** and **LAPS Settings**, which the Platform API doesn't offer. It's also tried if the Platform API refuses a request | A sheet that opens when you select one of those sections, or **Add Pro / Classic** on the Sections screen |

### The sign-in screen

| Field | What to enter |
|---|---|
| **Server URL** | Your Jamf Pro address. It's only used for links and headings in the report. API calls go through the Platform API gateway |
| **Client ID** and **Client Secret** | The client credentials of an API integration created in **Jamf Account** |
| **Region** | **US**, **EU** or **APAC**: where the integration is hosted. Tokens only work in their own region |
| **Scope** | **Environment ID** or **Tenant ID**, matching how the integration was created in Jamf Account. The wrong one is refused with HTTP 403 |
| **Environment** / **Tenant** | The ID from the integration's details panel in Jamf Account. It's sent with every request |

Platform API sign-in uses client credentials, so it **needs a licence once the free trial has ended**.

**Check & Continue** gets a token, then makes one cheap request to prove the Environment or Tenant ID is right, so a wrong ID fails here and not halfway through a report. Platform API tokens last 15 minutes and a new one is requested before each expires.

Tick **Save to Keychain** (needs a licence once the free trial has ended) to store the credentials so they're filled in next time. Leaving it unticked doesn't delete credentials you saved before. **Clear Saved** removes them after you confirm, and warns you if any automated reports rely on them.

### Pro / Classic sign-in for the remaining sections

The Sections screen shows a banner saying which sections need a Pro / Classic sign-in. Those sections can't be ticked until you've added one. Ticking one opens **Jamf Pro sign-in needed**:

- Choose **Username & Password** or **API Client** (API Client needs a licence once the trial has ended).
- The server is the Server URL you entered on the sign-in screen.
- Pro / Classic sign-ins saved under **Manage Servers** appear as buttons, so you don't have to retype them.
- **Sign In** checks the credentials before accepting them. They're kept for this session only.

Once added, the banner turns green and the sections use that sign-in. If the Pro / Classic sign-in fails when the report runs, those sections are skipped and the report says why.

The Jamf Pro session token is invalidated as soon as each task finishes and is never written to disk. If Jamf throttles a request (HTTP 429) or is briefly unavailable (503, 504), the request is retried up to three times, waiting as long as the server's `Retry-After` header asks, up to 30 seconds. See the [[Security FAQ]].

Every request to Jamf Pro and the Platform API carries the User-Agent `MDM-Reporting-Tool/<version>`, so the app's traffic can be identified in Jamf Pro and proxy logs. See [[Jamf Integration Reference]].

---

## Platform Blueprints

The **Platform Blueprints** section reads Blueprints from the Jamf Platform API.

- If you signed in with **Scope: Environment ID**, the same credentials are used. There's nothing more to enter.
- If you signed in with **Tenant ID**, ticking Platform Blueprints opens **Jamf Platform API sign-in needed**. Enter a region, client ID, client secret and **Environment ID**. They're checked before they're accepted and kept for this session.

---

## Saved servers

If you report on more than one instance, save each as a server profile and reconnect without retyping anything. Profiles are saved in the app's preferences, with their secrets in the Keychain.

<p align="center">
  <img src="images/03-saved-servers.png" alt="Saved servers" width="470">
  <img src="images/04-add-server.png" alt="Add server" width="400">
</p>

Saved profiles can also be attached to a scheduled agent, so an unattended run never depends on whatever happens to be typed into the app — see [[Automated Reports]].

The manager has two tabs:

| Tab | Holds |
|---|---|
| **Jamf Pro** | Platform API sign-ins (shown as buttons on the sign-in screen), and Username & Password or API Client sign-ins (shown in the Pro / Classic sheet) |
| **Platform API** | Jamf Platform API credentials for Platform Blueprints |

- **Adding** a profile needs a server URL and the credentials for its method. A Platform API profile also needs its region, scope and ID.
- **Editing** a profile: leave the password or secret blank to keep the saved one. If you switch method, you have to enter the new secret.
- **Deleting** a profile asks you to confirm. If any automated reports use it, they're named, because they'll fail until you choose another server for them.

---

## Permission check

After signing in, the app checks what the credentials can read and shows exactly what's granted and what's missing.

![Permissions verified](images/05-permissions-verified.png)

### Platform API

The Platform API doesn't list an integration's permissions, so the app makes one small read-only request for each capability the report uses. A success means granted, HTTP 401 or 403 means missing, and any other answer (for example a 404 for a feature your Jamf Pro doesn't have) is left out of both lists. It checks these 32 capabilities:

| | | |
|---|---|---|
| `devices:read` | `device-groups:read` | `extension-attributes:read` |
| `sites:read` | `buildings:read` | `departments:read` |
| `categories:read` | `scripts:read` | `packages:read` |
| `accounts:read` | `prestage-enrollments:read` | `patch-management-software-titles:read` |
| `sso-settings:read` | `smtp-server:read` | `distribution-points:read` |
| `volume-purchasing-locations:read` | `retention-policy:read` | `computer-check-in:read` |
| `re-enrollment:read` | `onboarding:read` | `policies:read` |
| `configuration-profiles:read` | `applications:read` | `network-segments:read` |
| `restricted-software:read` | `webhooks:read` | `user-extension-attributes:read` |
| `advanced-device-searches:read` | `dock-items:read` | `disk-encryption-configurations:read` |
| `activation-code:read` | `users:read` | |

Give the integration read access for the sections you use in **Jamf Account**.

### Pro / Classic

A Pro / Classic sign-in is checked against these 18 core read privileges:

| | |
|---|---|
| Read Accounts | Read Computers |
| Read Mobile Devices | Read Policies |
| Read Scripts | Read Packages |
| Read macOS Configuration Profiles | Read iOS Configuration Profiles |
| Read Categories | Read Departments |
| Read Buildings | Read Sites |
| Read Computer Extension Attributes | Read Mobile Device Extension Attributes |
| Read API Roles | Read API Integrations |
| Read SMTP Server | Read SSO Settings |

Everything the tool needs is **read-only**. It never writes to your Jamf instance.

Some sections read more than these, for example **Read Mac Applications**, **Read Restricted Software**, **Read Dock Items** and **Read Network Segments**. If one is missing, the section that needs it shows no data.

### A read-only API role for a Pro / Classic sign-in

If you use a Pro / Classic API client, create an API role in **Jamf Pro → Settings → System → API roles and clients** with these privileges. They're all read-only. Leave out the ones for sections you don't use: [Privileges by section](Jamf-Integration-Reference#privileges-by-section) says which section needs which.

```
Read Accounts
Read Activation Code
Read Advanced Computer Searches
Read Advanced Mobile Device Searches
Read API Integrations
Read API Roles
Read Automatically Renew MDM Profile Settings
Read Buildings
Read Categories
Read Computer Check-In
Read Computer Extension Attributes
Read Computer PreStage Enrollments
Read Computers
Read Departments
Read Disk Encryption Configurations
Read Distribution Points
Read Dock Items
Read iOS Configuration Profiles
Read Local Admin Password Settings
Read Mac Applications
Read macOS Configuration Profiles
Read Mobile Device Apps
Read Mobile Device Extension Attributes
Read Mobile Device PreStage Enrollments
Read Mobile Devices
Read Network Segments
Read Onboarding Configuration
Read Packages
Read Patch Management Software Titles
Read Policies
Read Re-enrollment
Read Restricted Software
Read Retention Policy
Read Scripts
Read Sites
Read Smart Computer Groups
Read Smart Mobile Device Groups
Read SMTP Server
Read SSO Settings
Read Static Computer Groups
Read Static Mobile Device Groups
Read User Extension Attributes
Read Volume Purchasing Locations
Read Webhooks
```

Then create an **API client**, assign the role, enable it and generate a client secret. Jamf sometimes renames privileges between versions: if a name doesn't match exactly, pick the nearest one.

> A missing privilege doesn't stop the run. You can **Go Back** and fix the role, or **Proceed Anyway**, in which case sections that need the missing privileges show no data.

If the app can't read the account's privileges at all (a network error, or an account that can't read user accounts or API roles), the sheet says **Couldn't Verify Permissions** and shows the unconfirmed privileges with a **?** instead of a red ✗. You can still continue, but sections the account can't read may be missing data.

## Next

- [[Report Sections]] — what Jamf Pro can report on
- [[Security Audit]]: the Jamf-only Compliance Benchmarks audit
- [[Application Version Check]]: the Jamf-only installed-version check
