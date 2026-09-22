# Architecture

A SwiftUI macOS app (macOS 15+, Swift 5), bundle identifier `au.mdmmagic.MDMReportingTool`. No third-party dependencies — HTTP, ZIP/DOCX writing, PDF export and HTML parsing are all done in Swift directly.

## Project structure

```
MDM_Reporting_Tool/
├── Models/       GlobalAppCoordinator, AppStep, per-platform Credentials & ReportSection
│                 enums, JamfServerProfile, JamfIntegrationConfig, ReportAgent,
│                 MSCPBaseline, SecurityAuditResult
├── Reporting/
│   ├── Sections/ one file per report section (90 files across the three platforms)
│   └──           GlobalHTMLReportRenderer, per-platform ReportRunner / SectionGenerator,
│                 JamfAnalysis, SecurityAuditRenderer, GlobalMDMmagicLogoData
├── Services/     per-platform APIClient, GlobalKeychainService, JamfServerStore,
│                 SecurityAuditEngine, JamfComplianceBenchmarkService, MSCPRuleService,
│                 XProtectVersionService, ReportDiff, ReportOutputLocator, PDFExporter,
│                 DocxExporter, GuidanceDocxGenerator, WebhookService, AgentRunner,
│                 AgentStore, LicenseService, GlobalDebugLogger, AppLogger
└── Views/        GlobalMDMSelectionView, per-platform Auth/Sections views,
                  JamfSavedServersView, JamfIntegrationsView, ReportExtrasView,
                  GlobalProgressRunView, GlobalCompletionView, ReportCompareView,
                  AgentsView, AgentEditView, GlobalPreferencesView,
                  LicenseActivationView, GlobalAppChrome

cloudflare-worker/  licence activation/validation worker (worker.js, wrangler.toml)
wiki/               this wiki
```

## How a run flows

```
GlobalAppCoordinator (AppStep)
        │
        ├─ 2 · Auth ──────────► <Platform>APIClient.authenticate()
        │                       JamfAPIClient.checkPrivileges()
        │
        ├─ 4 · Sections ──────► Set<...SectionID>
        │
        └─ 5 · Generate ──────► <Platform>ReportRunner
                                   │
                                   ├─ for each selected section:
                                   │     SectionGenerator.generate(api:renderer:)
                                   │     └─ writes into HTMLReportRenderer
                                   │
                                   ├─ Jamf only: JamfAnalysis.collect() once,
                                   │     then AnalysisSectionGenerator per analysis section
                                   │
                                   ├─ optional: SecurityAuditEngine.run()
                                   │
                                   └─ render → ReportOutputLocator.resolveFolder()
                                         ├─ PDFExporter / DocxExporter
                                         ├─ GuidanceDocxGenerator
                                         └─ WebhookService (Teams / Slack)
                                                    │
                                                    ▼
                                            ReportResult → 6 · Done
```

`ReportResult` carries the HTML URL plus any PDF, DOCX, guidance DOCX and debug folder, along with the section and API-call counts shown on the completion screen.

## Key design points

**One file per section.** Each section is a `SectionGenerator` — an ID, a display name, and one `generate` function that calls the API and writes into the renderer. Sections don't know about each other, so adding one means adding a case to the platform's `SectionID` enum, adding the file, and registering it in the factory. Nothing else changes.

```swift
protocol SectionGenerator {
    var id: ReportSectionID { get }
    var displayName: String { get }
    func generate(api: JamfAPIClient, renderer: HTMLReportRenderer) async
}
```

**Analysis is separate.** Jamf's Analysis sections need cross-object context, so `JamfAnalysis` collects everything once and the analysis generators read derived views off it (`unusedScripts`, `unusedPackages`, `unusedGroups`, `policiesWithEventTriggers`, …) via `AnalysisSectionGenerator`. One collection pass, nine sections.

**Secrets only in the Keychain.** `GlobalKeychainService` holds every credential — interactive, saved server profiles, agent-specific credentials, SMTP passwords, upload auth headers. Stored configuration (`JamfServerStore`, `AgentStore`) holds references, never secrets.

**Self-contained output.** `GlobalHTMLReportRenderer` inlines CSS, JS and the logo, so the report is one portable file. `DocxExporter` builds Office Open XML and writes the ZIP directly in Swift — no subprocess and no blocking calls. `ReportDiff` reads that same HTML back into structured data, which is what makes [[Comparing Reports]] possible without a separate export format.

**Shared output resolution.** `ReportOutputLocator` is used by both the Jamf report runner and the standalone security-audit export, so everything from one run lands together.

**Read-only, always.** Every API client only ever reads. The Jamf privilege preflight, the Graph `.default` scope against read-only application permissions, and the Iru token check all reflect that.

## Building

```bash
open MDM_Reporting_Tool.xcodeproj
```

Run the `MDM_Reporting_Tool` scheme. See [[Getting Started]] for requirements.
