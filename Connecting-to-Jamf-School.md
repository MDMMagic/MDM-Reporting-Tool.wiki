# Connecting to Jamf School

*New in 1.1.0.* Jamf School is read with your school's address, its Network ID and an API key.

## What you need

| Field | Where it comes from |
|---|---|
| **Server URL** | Your Jamf School address, e.g. `yourschool.jamfcloud.com`. A pasted `https://`, a path or a trailing slash are removed |
| **Network ID** | Jamf School → **Devices → Enroll Device(s)** |
| **API Key** | Jamf School → **Organization → Settings → API**. Read access is enough, because the report only reads data |

Spaces and line breaks pasted around the values are trimmed. Jamf School needs a licence once the free trial has ended.

Jamf School is a separate product from Jamf Pro, with its own API. It doesn't use the Jamf Platform API.

## Saved servers

Save each school as a profile and reconnect without retyping anything. The API key is kept in the Keychain. **Save to Keychain**, **Clear Saved** and deleting a profile work the same way as for [Jamf Pro](Connecting-to-Jamf-Pro#saved-servers).

## Connection and permission check

**Test & Continue** signs in, then checks what the API key can read, with one small read-only request for each:

| | | |
|---|---|---|
| Locations | Devices | Device groups |
| Users | User groups | Classes |
| Apps | Profiles | Automated Device Enrollment |
| iBeacons | | |

A missing permission doesn't stop the run. You can **Proceed Anyway**, and the sections that need it show no data.

## Next

- [Report Sections](Report-Sections#jamf-school--14-sections): the 14 Jamf School sections
