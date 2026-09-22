# Connecting to Jamf Pro

![Jamf Pro authentication](images/02-jamf-auth.png)

## Server URL

Accepts either a bare instance name (`your-instance`) or a full URL (`https://your-instance.jamfcloud.com`).

## Authentication methods

| Method | Credentials | Notes |
|---|---|---|
| **Username & Password** | Jamf Pro user account | Uses the Classic/Pro token exchange. Privileges are read from the matching account. |
| **API Client** | Client ID + client secret | OAuth client credentials. Privileges are read from the API role attached to the client. |

Tick **Save to Keychain** to store the credentials in the macOS Keychain (`GlobalKeychainService`) so they're prefilled next time.

**Check & Continue** authenticates first — a wrong URL, expired secret, or disabled account fails here, not halfway through a report.

---

## Saved servers

If you report on more than one instance, save each as a server profile and reconnect without retyping anything. Profiles live in `JamfServerStore`, with their secrets in the Keychain.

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

> Missing a privilege doesn't hard-block the run: you can go back and fix the role, or continue and accept that the affected sections will come back empty or partial.

## Next

- [[Report Sections]] — what Jamf Pro can report on
- [[Security Audit]] — the Jamf-only Compliance Benchmarks pass
