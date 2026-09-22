# Troubleshooting

There are three levels of diagnostic detail, from least to most verbose.

---

## 1 · Diagnostics log

**Preferences → Diagnostics** captures API and section logs from report runs, with **Copy All**, **Save to File**, and **Clear**.

<p align="center">
  <img src="images/23-preferences-diagnostics.png" alt="Preferences — Diagnostics" width="560">
</p>

Logs appear here after a run — an empty panel just means nothing has been generated yet this session.

## 2 · Debug log file

The **Write a debug log file during report generation** toggle (`pref.enableDebugLog`, off by default) writes a running step-by-step log to:

```
~/Library/Application Support/com.mdmmagic.MDMReportingTool/MDMTool_debug.txt
```

Useful when a run fails or hangs and you need to know which step it got to.

## 3 · Debug Mode (raw API responses)

**Save raw API responses to a debug folder**, on the **Options** step of a run (or per-agent):

![Output and integrations](images/06-output-integrations.png)

Every API request body is written to a `debug/` folder beside the report. This is the first thing to enable when a section renders oddly — it tells you whether the API returned something unexpected or the tool parsed it wrong.

---

## Common problems

| Symptom | Likely cause |
|---|---|
| **Auth fails at step 2** | Wrong URL/subdomain, expired secret, or a disabled account. The error names which. For Iru, an HTTP 401/403 means the token or the subdomain is wrong. |
| **A Jamf section is empty or partial** | A missing read privilege. Re-run the preflight — see [[Connecting to Jamf Pro]]. |
| **Intune assignments show bare GUIDs** | `Group.Read.All` hasn't been granted or consented — see [[Connecting to Microsoft Intune]]. |
| **Security audit finds no baselines** | The Jamf instance has no Compliance Benchmarks configured, or uses a legacy mSCP scan method, which isn't supported — see [[Security Audit]]. |
| **Security audit shows rule IDs instead of titles** | GitHub was unreachable. The audit results are still valid. |
| **Scheduled agent didn't run** | Agents only run while the app is open — see [[Automated Reports]]. |
| **Report saved somewhere unexpected** | The configured save path wasn't writable, so it fell back — see [Where reports are saved](Getting-Started#where-reports-are-saved). |
| **App is licence-locked** | See [[Licensing]]. |

## Reporting an issue

Open an issue at [MDM-Reporting-Tool/issues](https://github.com/MDMMagic/MDM-Reporting-Tool/issues) with the run's diagnostics log attached, and the `debug/` folder if the problem is a specific section. Redact instance URLs and any identifying data first — the raw API captures contain real inventory.
