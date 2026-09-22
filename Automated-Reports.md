# Automated Reports (Agents)

Agents generate and deliver reports on a schedule.

<p align="center">
  <img src="images/20-agents.png" alt="Automated reports" width="620">
</p>

> **Agents run while the app is open.** This is an in-app scheduler, not a launch daemon — if the app isn't running, scheduled runs don't fire.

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
| **Debug Mode** | Saves raw API responses alongside the report — see [[Troubleshooting]] |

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

The same section picker as an interactive run — all sections are selected by default. See [[Report Sections]].

---

## Delivery

Each agent can deliver its output through any combination of:

| Channel | Detail |
|---|---|
| **Slack** | Webhook summary on completion |
| **Microsoft Teams** | Webhook summary on completion |
| **Email** | SMTP with host, port, username, from/to addresses and TLS; the report can be attached |
| **HTTP upload** | `PUT` to any destination that accepts a file — a presigned S3 URL, WebDAV, or an internal endpoint — with an optional auth header (e.g. `Bearer <token>`) |

SMTP passwords and upload auth headers are held in the Keychain, never in the agent's stored configuration.

## Output location

The agent's own save folder if one is set, otherwise `~/Desktop/AgentReports/<Agent_Name>/`. Filenames are timestamped, so a daily agent naturally builds a history you can diff — see [[Comparing Reports]].

## Implementation

`ReportAgent` (model) · `AgentStore` (persistence) · `AgentRunner` (scheduling, execution, delivery) · `AgentsView` / `AgentEditView` (UI)
