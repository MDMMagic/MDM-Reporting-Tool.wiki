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
| **Report Logo** | `pref.customLogoData` | Your own logo in the report **sidebar**, on every report. **Reset to Default** restores the MDM Magic mark. It's no longer used in the top banner. PNG, JPEG, GIF or TIFF up to 20 MB, scaled down to 512 pixels |
| **Report Title** | `pref.reportTitle` | Blank uses the default title |
| **Report Footer** | `pref.footerText` | Blank uses the default footer text |
| **Save path** | `pref.savePath`, `pref.saveBookmark` | Where Jamf Pro, Intune and Iru reports land; see [Where reports are saved](Getting-Started#where-reports-are-saved). Agents have their own save folder. The app keeps permission to write to the folder you choose after it restarts. **Reset** goes back to the default, `~/Desktop` |

Title and footer can also be overridden for a single run from the **Customise Report** panel on the sections step, without changing the saved default.

The same panel has a **Customer Logo**, shown centred in that report's top banner. It isn't saved and starts empty on every run. With no customer logo, the banner shows just the title. See [The HTML Report](The-HTML-Report#branding).

## Diagnostics

<p align="center">
  <img src="images/23-preferences-diagnostics.png" alt="Preferences — Diagnostics" width="560">
</p>

**Clear** asks you to confirm before deleting the log, so you can save it first if you might need it for support. If **Save to File** fails, the app tells you why.

See [[Troubleshooting]].
