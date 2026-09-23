# Licensing

There's no time-limited trial. Without a licence the app runs in a limited mode that covers Jamf Pro settings reports only. A licence unlocks everything else. Licence status shows as a badge in the app header and in the About window.

<p align="center">
  <img src="images/24-license.png" alt="Licence" width="450">
  <img src="images/25-about.png" alt="About" width="420">
</p>

## What works without a licence

| Feature | Unlicensed | Licensed |
|---|---|---|
| Jamf Pro HTML reports | ✅ | ✅ |
| Jamf Pro **Settings** sections (API integrations, roles, SMTP, SSO, LAPS and more) | ✅ | ✅ |
| Jamf **Computers**, **Mobile Devices**, **Security**, **Analysis** and **Unused** sections | — | ✅ |
| **Microsoft Intune** and **Iru** | — | ✅ |
| Jamf **API Client** authentication (username/password works without a licence) | — | ✅ |
| **PDF / DOCX** export | — | ✅ |
| **Teams / Slack** webhooks | — | ✅ |
| **Save to Keychain** | — | ✅ |
| **Automated reports** (agents) | — | ✅ |

Locked options show a padlock and **Licensed Only**. Clicking one opens the licence window. Without a licence, the header badge reads **EXPIRED** and the MDM screen offers to enter a key.

## Activation

**Manage License** in the About window (or clicking the header badge) opens the activation view. Keys look like `MDMRT-…` (29 characters without dashes).

- `LicenseService` sends the key and the Mac's hardware serial number to the licence worker.
- The worker returns a signed (Ed25519) licence token tied to that Mac. The key and token are stored in the Keychain.
- The app checks the token's signature, machine binding and expiry on launch, and renews it in the background before it runs out.

The active key is shown masked. **Deactivate Licence** releases it from this Mac so it can be used on another.

Each Mac activates its own licence. If you deploy the app with MDM, every machine still needs activating.

## The worker

```
cloudflare-worker/
├── worker.js        activation / validation / deactivation endpoints
└── wrangler.toml    deployment config
```

Deployed with `wrangler deploy`. The worker base URL is set in `LicenseService`. What the worker stores is covered in the [[Security FAQ]].

`LicenseService` (`LicenceManager`) · `LicenseActivationView`
