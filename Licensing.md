# Licensing

The app is licence-gated — this edition has no trial period. Licence state is shown in the app chrome and in the About window.

<p align="center">
  <img src="images/24-license.png" alt="Licence" width="450">
  <img src="images/25-about.png" alt="About" width="420">
</p>

## What a licence unlocks

- Generate HTML reports for Jamf Pro
- Jamf Pro settings — API integrations, roles, SMTP, SSO, LAPS and more
- All MDM platforms — Jamf Pro, Intune and Iru
- All report sections — Computers, Mobile Devices and Analysis
- PDF export and webhook notifications — Teams and Slack
- Keychain credential saving

## Activation

**Manage License** in the About window opens the activation view. `LicenseService` activates and validates keys against a Cloudflare Worker; the active key is shown masked, and **Deactivate Licence** releases it from this machine.

## The worker

```
cloudflare-worker/
├── worker.js        activation / validation endpoints
└── wrangler.toml    deployment config
```

Deployed with `wrangler deploy`. The worker base URL is configured in `LicenseService`.

`LicenseService` · `LicenseActivationView`
