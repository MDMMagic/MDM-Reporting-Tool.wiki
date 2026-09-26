# Connecting to Microsoft Intune

Intune is read through the **Microsoft Graph API** using an Entra app registration with client-credentials (app-only) auth.

![Microsoft Intune authentication](images/11-intune-auth.png)

## What you need

| Field | Where it comes from |
|---|---|
| **Tenant ID** | Entra admin centre → Overview |
| **Client ID** | Your app registration → Overview |
| **Client Secret** | Your app registration → Certificates & secrets |

Tick **Save to Keychain** to store them for next time.

## Saved servers

If you report on more than one tenant, save each as a server profile (display name, tenant ID and client ID) and reconnect without retyping anything. Saved profiles appear as buttons under **Saved Servers** on the sign-in screen. Click one to fill in the form. The server button (**Manage saved servers**) opens the manager, where you can add, edit and delete profiles.

Profiles are saved in the app's preferences, and each client secret is kept in the Keychain.

## Required Graph permissions

Grant these as **application** permissions on the app registration, with admin consent:

| Permission | Why |
|---|---|
| `DeviceManagementConfiguration.Read.All` | Configuration profiles, compliance policies, scripts, custom attributes, update policies |
| `DeviceManagementManagedDevices.Read.All` | Managed device inventory and enrolment data |
| `DeviceManagementApps.Read.All` | Apps, app categories, app protection policies, eBooks, VPP tokens |
| `Group.Read.All` | Resolving group names in assignment columns — without it, assignments show as bare GUIDs |

The tool requests the `https://graph.microsoft.com/.default` scope, so it gets exactly the application permissions consented on the registration and nothing more. All four are read-only.

**Test & Continue** performs a real token request and a live call before moving on.

## Next

- [[Report Sections]] — the 23 Intune sections
