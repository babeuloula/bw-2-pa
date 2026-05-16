# Bitwarden to Proton Authenticator

A single-file, client-side HTML tool that converts a **Bitwarden Password Manager** JSON export into a **Proton Authenticator**-compatible JSON file, ready to import directly.

> Proton Authenticator only supports imports from *Bitwarden Authenticator*, whose format differs significantly from a standard Bitwarden Password Manager vault export. This tool bridges that gap.

![screenshot](screenshot.jpg)

---

## Why this exists

When migrating TOTP codes stored in Bitwarden Password Manager to Proton Authenticator, you'll quickly notice that Proton's import screen only accepts exports from the Bitwarden Authenticator app — not from Bitwarden Password Manager. The two formats are incompatible:

| | Bitwarden Password Manager | Proton Authenticator |
|---|---|---|
| TOTP location | `items[].login.totp` | `entries[].content.uri` |
| Root structure | `{ items: [...] }` | `{ version: 1, entries: [...] }` |
| URI format | raw secret or `otpauth://` | always a full `otpauth://` URI |

This tool reads the Password Manager format and outputs valid Proton Authenticator JSON.

---

## Usage

No installation, no server, no account required.

1. **Export your vault** from Bitwarden Password Manager  
   *Tools → Export Vault → Format: JSON (unencrypted)*

2. **Open** `bitwarden-to-proton-authenticator.html` in any modern browser  
   (Chrome, Firefox, Edge — double-click the file on Windows/macOS/Linux)

3. **Drop** your `bitwarden_export_*.json` file onto the page

4. **Click** *Analyze & convert* — review the list of detected TOTP entries

5. **Click** *Download converted JSON* → saves `proton_authenticator_import.json`

6. **Import** into Proton Authenticator  
   *Settings → Import → Proton Authenticator → select the file*

---

## Output format

The generated file matches the native Proton Authenticator export structure exactly:

```json
{
  "version": 1,
  "entries": [
    {
      "id": "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx",
      "content": {
        "uri": "otpauth://totp/Issuer:account?secret=SECRET&issuer=Issuer&algorithm=SHA1&digits=6&period=30",
        "entry_type": "Totp",
        "name": "Issuer (account)"
      },
      "note": ""
    }
  ]
}
```

### What gets converted

- ✅ Items of type **Login** with a TOTP field (`login.totp`)
- ✅ Both formats of the TOTP field:
  - Full `otpauth://totp/...` URI (preserves algorithm, digits, period)
  - Raw Base32 secret (defaults to SHA1 / 6 digits / 30s)
- ✅ Issuer and account name extracted from the URI label or the vault item name
- ✅ UUID v4 generated for each entry
- ⏭ Items without a TOTP field are silently skipped (non-TOTP logins, cards, identities, etc.)

---

## Privacy & security

- **100% client-side** — the file is parsed in your browser using vanilla JavaScript. No data is sent to any server.
- **No dependencies** to install. No build step. One `.html` file.
- **Sensitive data in plain text** — both the Bitwarden export and the converted file contain your TOTP secrets unencrypted. Delete both files immediately after the import is complete.

---

## Files

```
.
├── bitwarden-to-proton-authenticator.html   # The tool — open this in your browser
└── README.md
```

---

## Browser support

Any modern browser with support for the `URL` API and `FileReader`. Tested on Chrome 120+, Firefox 121+, Edge 120+.

---

## License

MIT
