# Automated Reports (Agents)

Agents generate and deliver reports on a schedule.

<p align="center">
  <img src="images/20-agents.png" alt="Automated reports" width="620">
</p>

> **Agents run while the app is open.** This is an in-app scheduler, not a launch daemon. It checks for due agents every minute, and if the app isn't running, scheduled runs don't happen.

> **Agents need a licence.** Without an active licence, a due agent fails with *"A valid licence is required to run automated reports."* See [[Licensing]].

---

## Creating an agent

<p align="center">
  <img src="images/21-agent-edit.png" alt="New agent" width="580">
</p>

### General

| Field | Notes |
|---|---|
| **Name** | Also used for the default output folder name |
| **MDM** | Jamf Pro, Microsoft Intune, or Iru |
| **Output** | HTML Only, HTML + PDF, or HTML + DOCX |
| **Debug Mode** | Saves raw API responses in a `debug-<timestamp>` folder in the app's Application Support folder, not next to the report. See [[Troubleshooting]] |

### Credentials

By default the agent uses the credentials saved in the app's Keychain for that platform. Turn on **Use agent-specific credentials** to give it its own — either a [saved server profile](Connecting-to-Jamf-Pro#saved-servers) or a separate credential set, stored separately in the Keychain.

This matters: an unattended run shouldn't depend on whatever happens to be typed into the app at the time. **Test Connection** verifies the agent's own credentials before you save it.

### Schedule

| Frequency | Behaviour |
|---|---|
| Every Hour | Interval-based |
| Every 6 Hours | Interval-based |
| Every 12 Hours | Interval-based |
| Daily | At a specific time of day |
| Weekly | At a specific time on a specific weekday |

### Report Sections

The same section picker as an interactive run, with all sections selected by default. See [[Report Sections]].

Agents produce the main report only. The Jamf-only extras ([[Security Audit]], [[Application Version Check]]) aren't available in scheduled runs.

---

## Delivery

Each agent can deliver its output through any combination of:

| Channel | Detail |
|---|---|
| **Slack** | Webhook summary on completion |
| **Microsoft Teams** | Webhook summary on completion |
| **Email** | SMTP with host, port (default 587), username, password, from address and comma-separated recipients. The report is attached unless you turn off **Attach report file** |
| **HTTP upload** | `PUT` to any destination that accepts a file — a presigned S3 URL, WebDAV, or an internal endpoint — with an optional auth header (e.g. `Bearer <token>`) |

SMTP passwords and upload auth headers are stored in the Keychain, never in the agent's saved settings.

Email is always sent over TLS (STARTTLS). There's no option to send without it, and if the server can't do TLS, the email isn't sent. The SMTP password is passed to `curl` in a temporary file only the current user can read (`0600`), never on the command line, and the file is deleted straight after sending. See the [[Security FAQ]].

## Output location

The agent's own save folder if one is set, otherwise `~/Desktop/AgentReports/<Agent_Name>/`. Filenames are timestamped, so a daily agent naturally builds a history you can diff — see [[Comparing Reports]].

## Implementation

`ReportAgent` (model) · `AgentStore` (persistence) · `AgentRunner` (scheduling, execution, delivery) · `AgentsView` / `AgentEditView` (UI)
