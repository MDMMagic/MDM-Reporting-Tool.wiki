# Connecting to Iru

Iru is read with a tenant subdomain and an API bearer token.

## What you need

| Field | Where it comes from |
|---|---|
| **Subdomain** | Your tenant, e.g. `acme` |
| **API Token** | Issued from the Iru admin console |

## Subdomain handling

You can paste the bare tenant name, the dashboard URL, or the full API host — `IruCredentials.normalizedBaseURL` works out the right API endpoint either way, including EU-region tenants:

| You enter | Resolves to |
|---|---|
| `acme` | `acme.api.kandji.io` |
| `acme.kandji.io` | `acme.api.kandji.io` |
| `acme.api.kandji.io` | `acme.api.kandji.io` |
| `acme.eu.kandji.io` | `acme.api.eu.kandji.io` |
| `acme.api.eu.kandji.io` | `acme.api.eu.kandji.io` |

A leading `https://` or `http://` is stripped, and case doesn't matter.

## Saved servers

If you report on more than one tenant, save each as a server profile (display name and subdomain) and reconnect without retyping anything. Saved profiles appear as buttons under **Saved Servers** on the sign-in screen. Click one to fill in the form. The server button (**Manage saved servers**) opens the manager, where you can add, edit and delete profiles.

Profiles are saved in the app's preferences, and each API token is kept in the Keychain.

## Connection test

The tool verifies the token against a cheap authenticated endpoint before continuing. An HTTP 401/403 here means the token or the tenant subdomain is wrong — the error message tells you which to check.

All Iru endpoints used are read-only, and paginated responses are followed automatically.

## Next

- [[Report Sections]] — the 15 Iru sections
