# Connecting to Jamf Pro

![Jamf Pro authentication](images/02-jamf-auth.png)

## Server URL

Accepts either a bare instance name (`your-instance`) or a full URL (`https://your-instance.jamfcloud.com`). A URL entered with `http://` is changed to `https://`, so credentials and tokens are never sent unencrypted.

## Authentication methods

| Method | Credentials | Notes |
|---|---|---|
| **Username & Password** | Jamf Pro user account | Uses the Classic/Pro token exchange. Privileges are read from the matching account. |
| **API Client** | Client ID + client secret | OAuth client credentials. Privileges are read from the API role attached to the client. **Needs a licence once the free trial has ended.** Recommended: a dedicated client with a read-only API role. |

Tick **Save to Keychain** (needs a licence once the free trial has ended) to store the credentials in the macOS Keychain so they're filled in next time. **Clear Saved** removes them.

The Jamf session token is invalidated as soon as each task finishes and is never written to disk. See the [[Security FAQ]].

**Check & Continue** authenticates first — a wrong URL, expired secret, or disabled account fails here, not halfway through a report.

---

## Saved servers

If you report on more than one instance, save each as a server profile and reconnect without retyping anything. Profiles are saved in the app's preferences, with their secrets in the Keychain.

<p align="center">
  <img src="images/03-saved-servers.png" alt="Saved servers" width="470">
  <img src="images/04-add-server.png" alt="Add server" width="400">
</p>

Saved profiles can also be attached to a scheduled agent, so an unattended run never depends on whatever happens to be typed into the app — see [[Automated Reports]].

---

## Required privileges

After authenticating, the tool preflights the account (or API role) against the read privileges the report needs and shows exactly what's granted and what's missing.

![Permissions verified](images/05-permissions-verified.png)

The 19 checked privileges:

| | |
|---|---|
| Read Jamf Pro User Accounts | Read Computers |
| Read Mobile Devices | Read Policies |
| Read Scripts | Read Packages |
| Read Configuration Profiles | Read macOS Configuration Profiles |
| Read Mobile Device Configuration Profiles | Read Categories |
| Read Departments | Read Buildings |
| Read Sites | Read Computer Extension Attributes |
| Read Mobile Device Extension Attributes | Read API Roles |
| Read API Integrations | Read SMTP Server |
| Read SSO Settings | |

Everything the tool needs is **read-only** — it never writes to your Jamf instance.

Some sections also read objects outside these 19, for example **Read Mac Applications**, **Read Restricted Software**, **Read Dock Items** and **Read Network Segments** for the **Unused** sections in [[Report Sections]]. The preflight doesn't check these. If one is missing, the section that needs it shows no data.

> A missing privilege doesn't stop the run. You can **Go Back** and fix the role, or **Proceed Anyway**, in which case sections that need the missing privileges show no data.

## Next

- [[Report Sections]] — what Jamf Pro can report on
- [[Security Audit]]: the Jamf-only Compliance Benchmarks audit
- [[Application Version Check]]: the Jamf-only installed-version check
