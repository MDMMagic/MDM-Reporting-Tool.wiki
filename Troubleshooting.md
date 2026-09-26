# Troubleshooting

There are three levels of diagnostic detail, from least to most verbose.

---

## 1 · Diagnostics log

**Preferences → Diagnostics** shows the activity log from report runs (API calls and section progress), with **Copy All**, **Save to File**, and **Clear**. The log is kept in `logs.json` in the app's Application Support folder, up to 2,000 entries. It never includes passwords, secrets or tokens.

<p align="center">
  <img src="images/23-preferences-diagnostics.png" alt="Preferences — Diagnostics" width="560">
</p>

An empty panel just means no report has been run yet, or the log has been cleared.

## 2 · Debug log file

The **Write a debug log file during report generation** toggle (`pref.enableDebugLog`, off by default) writes a running step-by-step log to:

```
~/Library/Application Support/com.mdmmagic.MDMReportingTool/MDMTool_debug.txt
```

Useful when a run fails or hangs and you need to know which step it got to.

## 3 · Debug Mode (raw API responses)

**Save raw API responses to a debug folder**, on the **Options** step of a run (or per-agent):

![Output and integrations](images/06-output-integrations.png)

Every API response is written to a `debug-<timestamp>` folder in the app's Application Support folder (`MDM Reporting Tool/DebugLogs/`). It's kept away from the report folder so that zipping or sharing reports can't include raw inventory data by mistake. The completion screen has a **Debug** button that opens it. Sign-in responses, credentials and tokens are never saved. This is the first thing to enable when a section renders oddly — it tells you whether the API returned something unexpected or the tool parsed it wrong.

---

## Common problems

| Symptom | Likely cause |
|---|---|
| **Auth fails at step 2** | Wrong URL/subdomain, expired secret, or a disabled account. The error names which. For Iru, an HTTP 401/403 means the token or the subdomain is wrong. |
| **A Jamf section is empty or partial** | A missing read privilege. Re-run the preflight — see [[Connecting to Jamf Pro]]. |
| **Intune assignments show bare GUIDs** | `Group.Read.All` hasn't been granted or consented — see [[Connecting to Microsoft Intune]]. |
| **Security audit finds no baselines** | The Jamf instance has no Compliance Benchmarks configured, or uses a legacy mSCP scan method, which isn't supported — see [[Security Audit]]. |
| **Security audit shows rule IDs instead of titles** | GitHub was unreachable. The audit results are still valid. |
| **XProtect shows "Could not determine the latest XProtect versions"** | Apple's software update catalog was unreachable. The other Security Compliance checks are still valid. |
| **App version check says "Not found on Homebrew" / Unknown** | Homebrew doesn't have that app, or the name didn't match. Try the name as Homebrew lists it. See [[Application Version Check]]. |
| **App version check matches the wrong app** | The name matched more than one app. Click **Check Versions** and choose the right one when asked, or use a more specific name. |
| **"Some data could not be fetched" warning above Unused sections** | One or more Jamf lists failed to load (a network error or missing privilege). The warning names them. Results in the Unused group may be incomplete, so don't treat an empty table as clean. |
| **"Couldn't fetch" warning in an Intune Analysis section** | A Graph list failed to load, usually a missing permission. The results shown are incomplete. |
| **Intune, Iru, PDF/DOCX, webhooks, Security Audit or Application Version Check are locked** | These need a licence once the 72-hour trial has ended. See [[Licensing]]. |
| **Scheduled agent didn't run** | Agents only run while the app is open. See [[Automated Reports]]. |
| **Agent failed: "A valid licence is required…"** | Agents need an active licence. See [[Licensing]]. |
| **Report saved somewhere unexpected** | The configured save path wasn't writable, so it fell back — see [Where reports are saved](Getting-Started#where-reports-are-saved). |
| **App is licence-locked** | See [[Licensing]]. |

## Reporting an issue

Open an issue at [MDM-Reporting-Tool/issues](https://github.com/MDMMagic/MDM-Reporting-Tool/issues) with the run's diagnostics log attached, and the `debug-<timestamp>` folder if the problem is a specific section. Redact instance URLs and any identifying data first — the raw API captures contain real inventory.
