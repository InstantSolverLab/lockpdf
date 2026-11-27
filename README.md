# PDF Lock

Lock a PDF so it can't be edited, and certify it so any later change is detected. **One HTML file, fully offline, nothing uploaded.**

Download `dist/pdf-lock.html`, double-click it, drop in a PDF, and get back a locked copy. It needs no install, no server and no internet connection.

## What it does

- Encrypts the PDF with the PDF 2.0 standard security handler (**AES-256**, `/V 5 /R 6`), the same mechanism Adobe Acrobat uses for "Restrict editing".
- Sets permission flags: editing, page assembly, comments, form filling, copying and printing can each be allowed or blocked. Presets: *No editing*, *No editing or copying*, *Forms & comments only*, *View only*.
- Uses an **owner password** to lift the restrictions later. Leave it blank and a strong one is generated for you and shown once.
- Can also set an **open password** if you want the file to need a password to view at all.
- Keeps the content as it was: pages, text, images, links, form fields and metadata come through unchanged. Only the security layer is added.
- Optionally **certifies** the PDF with a digital signature (see below), so any later change is detected.
- Includes a **Check a PDF** tab that verifies signatures offline, on locked files too, with no password needed.

## Change detection (certification)

Restrictions can be bypassed, so PDF Lock can also make tampering *provable*. When you tick **Certify**, it adds a PDF certification signature (DocMDP) over every byte of the locked file:

- CMS / PKCS #7 detached signature (`/adbe.pkcs7.detached`), SHA-256 with RSA, with an ESS signing-certificate-v2 attribute
- The DocMDP level follows your permissions: *no changes* (1), *form filling & signing* (2), or *+ comments* (3)
- Signed after encryption, so the signature covers the exact bytes you distribute

**Signing identity.** Create one in the app (RSA-3072 self-signed certificate, valid 10 years) and save it as a `.p12` file to reuse, or load an existing `.p12`/`.pfx` (including RSA certificates from a certificate authority, which Acrobat trusts automatically). Give recipients your public certificate (`.cer`) or its SHA-256 fingerprint once, through a channel they trust.

**What recipients see**

| What happened to the file | Check a PDF tab | Adobe Acrobat |
|---|---|---|
| Untouched | ✅ Unchanged since certified | Certified, not modified |
| Content added afterwards (incremental save) | ⚠️/❌ Changed after it was certified | Changes reported / certification violated |
| Decrypted or rewritten (e.g. `qpdf --decrypt`) | ❌ Altered | Signature invalid |
| Signature stripped | – Not certified | No signature |
| Re-certified by someone else | ❌ Not from the expected sender (if the recipient has your certificate) | Different/untrusted signer |

The last two rows are why recipients should know which certificate to expect: a signature proves *who* signed and *that nothing changed*, but only against an identity the recipient already trusts. Chrome, Edge, Firefox and Preview display certified PDFs normally but don't check signatures; use Acrobat or the Check tab. The signing time comes from the signer's clock. There's no online timestamp, because the page never goes online.

## Privacy and offline use

- All processing happens in your browser tab with [pdf-lib](https://github.com/Hopding/pdf-lib) and the browser's built-in Web Crypto API.
- The page ships with a strict Content-Security-Policy (`default-src 'none'`), so the browser itself refuses any network request the page might try to make.
- It works from `file://` in current Chrome, Edge, Firefox and Safari.

## How strong is it?

Be honest with your users about this. Every PDF restriction tool has the same limits:

| | Without open password | With open password |
|---|---|---|
| Acrobat, Preview, Chrome, Edge, Firefox block editing | ✅ | ✅ |
| Content is unreadable without a password | ❌ | ✅ |
| Restrictions can be stripped by tools like `qpdf --decrypt` | Yes | Only by someone who knows the open password |

Permission flags are honoured by compliant readers but aren't cryptographically enforced: anyone who can open the file can, with the right tool, ignore them. Treat them as a strong deterrent. If confidentiality matters, set an open password.

Locking rewrites the file, so any existing digital signatures stop validating. Files that are already encrypted are rejected; remove their password first.

## Building from source

```bash
npm install
node build.js        # → dist/pdf-lock.html
```

`build.js` inlines `pdf-lib.min.js`, `forge.min.js`, `src/pdflock-core.js` and `src/pdfsign.js` into `src/index.template.html`.

The core is usable on its own (browser or Node 19+):

```js
const PDFLock = require('./src/pdflock-core.js');
const PDFSign = require('./src/pdfsign.js');
const id = await PDFSign.createIdentity({ name: 'Jane Doe', org: 'Acme' });  // or importIdentity(p12Bytes, pw)

const locked = await PDFLock.lockPdf(pdfBytes, {
  ownerPassword: 'change-me',
  userPassword: '',                 // optional
  permissions: { print: true, printHigh: true, copy: true, accessibility: true,
                 fillForms: false, annotate: false, assemble: false, modify: false },
  // optional certification
  certify: { mdp: 1, name: id.info.name, reason: 'Final version',
             sign: (chunks) => PDFSign.signDetached(id, chunks) },
});

// verification
const report = await PDFSign.verifyPdf(locked, { expectedFingerprint: id.info.fingerprint });
```

## Testing

`test/make_fixtures.py` generates sample PDFs (needs `reportlab` and `pikepdf`). `test/run_node.mjs` locks a file, `test/sign_node.mjs` locks and certifies one, and `test/verify_node.mjs` checks signatures, all from the command line. `test/hanko.py` validates with pyHanko. Output was checked with:

- `qpdf --check` / `--show-encryption`: valid structure, R6/AESv3, correct permission bits, user and owner passwords accepted (including non-ASCII ones)
- pdfium (Chrome's engine): every page renders pixel-identical to the original after decryption, with the same text and metadata
- pdf.js (Firefox's engine): opens, decrypts and reports the expected permissions
- [pyHanko](https://github.com/MatthiasValvekens/pyHanko): certification signatures intact, valid and trusted (given the certificate), covering the entire file, with the right DocMDP level; tampered files (incremental edit, decrypt and rewrite, stripped, impostor re-signature) are flagged, and the built-in verifier agrees in every case
- OpenSSL: generated certificates and `.p12` files are well-formed; modern (AES/PBKDF2-SHA256) and legacy `.p12` files import correctly
- headless Chrome end-to-end from `file://` with the network disabled

## License

MIT, see `LICENSE`. Bundles pdf-lib (MIT, © 2019 Andrew Dillon) and node-forge (BSD-3-Clause option, © Digital Bazaar). Their licenses are reproduced inside the built HTML file.
