# Preferences

Opened from the gear icon in the app chrome.

## General

<p align="center">
  <img src="images/22-preferences-general.png" alt="Preferences — General" width="560">
</p>

| Setting | Key | Notes |
|---|---|---|
| **Appearance** | `pref.appearance` | Auto, Light, or Dark — the app's own UI |
| **Report Colour Theme** | `pref.reportTheme` | Red, Blue, Green, Purple, Teal, Slate, Orange, Rose, Indigo, Amber, Cyan — drives the accent colour throughout the generated report |
| **Report Logo** | `pref.customLogoData` | Your own logo in the report **sidebar**, on every report. **Reset to Default** restores the MDM Magic mark. It's no longer used in the top banner |
| **Report Title** | `pref.reportTitle` | Blank uses the default title |
| **Report Footer** | `pref.footerText` | Blank uses the default footer text |
| **Save path** | `pref.savePath` | Where Jamf reports and agent output land; see [Where reports are saved](Getting-Started#where-reports-are-saved) |

Title and footer can also be overridden for a single run from the **Customise Report** panel on the sections step, without changing the saved default.

The same panel has a **Customer Logo**, shown centred in that report's top banner. It isn't saved and starts empty on every run. With no customer logo, the banner shows just the title. See [The HTML Report](The-HTML-Report#branding).

## Diagnostics

<p align="center">
  <img src="images/23-preferences-diagnostics.png" alt="Preferences — Diagnostics" width="560">
</p>

See [[Troubleshooting]].
