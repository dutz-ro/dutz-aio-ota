# dutz AIO (any)wall remover — OTA rules

Public OTA endpoint for the **dutz AIO (any)wall remover** extension.

- `latest.json` — signed rules bundle (ECDSA P-256 / SHA-256). `payload` is base64 of the rules JSON; the extension verifies `sha256` and the signature with the embedded public key before activation.
- `rules-src/rules.json` — readable source of the current rules (pattern-uri, selectori, rețete, liste de site-uri).

The extension checks this file every 24h and at startup. It never downloads or executes extension code from here; only declarative JSON rules. If the file is missing or invalid, the extension keeps its bundled/last valid rules.
