# Captured Tesla Toolbox client bundle

`n6kfvpjf.js` is an unchanged, minified third-party Tesla Toolbox JavaScript asset retained from a public client-bundle capture in November 2026. It is included for static research and attribution; it is not this project's original code and no license grant is claimed here.

- Recorded source: `https://toolbox.tesla.com/js/n6kfvpjf.js`. Historical URL availability may change.
- SHA-256: `87acc87611a9e72385c7ae1c18739d01a86a36276b638df179a8b008e9d397c3`.
- Size: 2,232,964 bytes.
- Evidence: static analysis only. This is a separately acquired historical web client, not an authenticated session or a version-matched capture of any particular vehicle's firmware.

The bundle contains a client path that prepares an ODIN WebSocket and sends a selected token object after connection. The surrounding client state includes a Tegra-related label. This establishes a code path in this historical client, not that the request ran, a token was issued or accepted, a CAN message triggered it, or that this client and any inspected MCU2 image were deployed together. See [the MCU2 diagnostic Ethernet notes](../../docs/seceth-can-trace.md).
