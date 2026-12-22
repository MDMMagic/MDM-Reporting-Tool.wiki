# Connecting to Fleet

*New in 1.1.0.* Fleet is read with your Fleet server address and an API token.

## What you need

| Field | Where it comes from |
|---|---|
| **Server URL** | Your Fleet server, e.g. `fleet.example.com`. A pasted `https://`, a page path such as `/hosts/manage`, or a trailing slash are removed |
| **API Token** | The token of an **API-only user**, or the token from **My account** in Fleet |

An API-only user with the **Observer** role is enough for most of the report, because it only reads data. Fleet only returns its server configuration to admin users, so **Server Information**, **Authentication & SSO**, **Email, Webhooks & Integrations** and **MDM & OS Update Settings** need an admin API-only user. With a non-admin token, those sections say so instead of showing empty tables.

Spaces and line breaks pasted around the URL or token are trimmed. Fleet needs a licence once the free trial has ended.

## Saved servers

As for the other platforms, save each Fleet server as a profile and reconnect without retyping anything. The token is kept in the Keychain. **Save to Keychain**, **Clear Saved** and deleting a profile work the same way as for [Jamf Pro](Connecting-to-Jamf-Pro#saved-servers).

## Connection and permission check

**Test & Continue** signs in, then checks what the token's role can read, with one small read-only request for each:

| | | |
|---|---|---|
| Hosts | Policies | Reports |
| Labels | Software | Vulnerabilities |
| Scripts | Activities (audit log) | Users |
| Server configuration (admin only) | MDM configuration profiles | |

A missing permission doesn't stop the run. You can **Proceed Anyway**, and the sections that need it show no data.

## Choosing platforms

After the Options step, **Select Fleet Platforms** lets you narrow the report to **macOS**, **Windows**, **Linux**, **iOS / iPadOS**, **Android** and **ChromeOS**. Hosts, OS versions, policies, labels, reports and profiles are filtered to the platforms you pick. Software is filtered by where it's installed from, and cross-platform sources such as Python packages or browser extensions are always shown. Instance-wide sections aren't affected. Every platform is selected by default.

Paged listings are followed up to 200 pages. If a listing is longer, the report says it's incomplete.

## Next

- [Report Sections](Report-Sections#fleet--26-sections): the 26 Fleet sections
